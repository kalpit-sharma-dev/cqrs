# CQRS agent — production service topology

> **Deploy shape withdrawn.** The 28 October 2026 review fixed the shape as front end → orchestration → agent → MCP → tools. “Four workloads” and “do not add MCP” in this note are no longer the build list. The map is `CQRS-MCP-Microservice-Architecture.md`. Decisions DD-01 to DD-18 in `CQRS-HLD.md`, the LLD contracts, and the cost and estate boundaries in this note still bind.

**Decision record.** What the CQRS team deploys on GCP, and how each hop communicates. Written against the HDFC agentic poster, the issue-resolution flow, and the constraint that an Agent Orchestrator calls this agent over A2A.

| Field | Value |
|---|---|
| Status | Estate boundary and cost controls still bind. The deploy count does not. |
| Language | Go |
| Data | Cloud SQL for PostgreSQL with pgvector. Memorystore Redis. |
| Models | NEEV chat API and NEEV embedding API only. Governance and cost sit in NEEV, above the model. CQRS does not host a model. |
| Place in the estate | One agent among FD, RD, Deposits, Fund Transfer, Statement, Home Loan, Credit Card, and others. CQRS does not implement those products. |
| Scale used for sizing | 5.5 crore customers, 1.5 crore daily logins. CQRS is invoked only when the orchestrator routes an issue here, not on every login. |

---

## 1. The number

**Create 4 deployable workloads. Not 33. Not one service per box on the poster.**

The poster’s “GKE Autopilot — 33 microservices” is the whole agent estate (orchestrator, domain agents, platform). It is not a CQRS build list. The poster’s read-model boxes are **packages inside one Go process**, run in parallel with a shared 800 ms deadline. Turning each box into a network service would spend the latency budget on mTLS hops and would multiply the NEEV and database connection cost.

| # | Workload | Process | Replicas in production | Why it is separate |
|---|---|---|---|---|
| 1 | `cqrs-agent` | Long-running Deployment | min 3, HPA, multi-zone | The A2A server. The only thing the orchestrator calls. Holds the hot path. |
| 2 | `cqrs-worker` | Long-running Deployment, Pub/Sub consumer | min 2 | CRM and ITSM are slow and fail independently. They must not sit inside the 800 ms answer. |
| 3 | `cqrs-indexer` | Cloud Run Job or CronJob, not a Service | 0 when idle. Schedule plus on-demand when a runbook changes | Embedding calls are batch. A request-path embedder would be the dominant NEEV cost. |
| 4 | `cqrs-admin` | Long-running Deployment, internal only | min 2 | Template, catalogue, and kill-switch writes. Different identity from the A2A principal. Must not be reachable by the orchestrator. |

**One** Cloud SQL PostgreSQL instance (HA, private IP, pgvector). **One** Memorystore Redis. **One** Pub/Sub topic set. No second vector database. No second cluster.

Logical packages inside `cqrs-agent` (not deployments): A2A handler, intent, context, health-cache reader, known-pattern search, decision, composer, NEEV client, payment-status client. That is the poster’s stage 1–3 and the resolution-flow stages, in one binary.

---

## 2. What already exists and must not be rebuilt

| Capability on the poster | Owner | CQRS action |
|---|---|---|
| Mobile Banking, NetBanking | Channels | None |
| Entry Gateway: OAuth 2.0, rate limit, bot protection, device risk | Platform | None. CQRS is not on the public internet. |
| Agent Orchestrator: routing, SLA, retry, circuit breaker | Platform | Implement the A2A **server** side only. |
| FD, RD, Deposits, Fund Transfer, Statement, Home Loan, Credit Card agents | Those teams | Do not call them. The orchestrator does. |
| NEEV chat API, embedding API, governance, cost, responsible-AI filters | Bank AI platform | HTTP client only. |
| Finacle, UPI switch, card switch, transaction gateway | Core / payments | Read through existing APIs. No writes. |
| CRM / ITSM | Existing | Create and update tickets. |
| Cloud Armor, IAM, Secret Manager, VPC Service Controls, Istio mTLS, Logging, Monitoring | GCP platform | Use them. Do not build a gateway or a secret store. |

---

## 3. Communication matrix

Use the cheapest correct mechanism. Do not put a protocol on a hop that does not need it.

| From | To | Mechanism | Not this | Sync or async | Timeout |
|---|---|---|---|---|---|
| Channel | Entry Gateway | HTTPS, TLS 1.3, OAuth 2.0 | A2A | Sync | Platform SLO |
| Entry Gateway | Agent Orchestrator | A2A over mTLS | Public REST from the app | Sync | Platform SLO |
| Agent Orchestrator | `cqrs-agent` | **A2A over mTLS** | MCP, public REST, gRPC from the channel | Sync task. Return before the orchestrator SLA | 800 ms read-model budget inside a hard 2.5 s task deadline |
| Package to package inside `cqrs-agent` | In-process Go call, `errgroup` | HTTP, gRPC, MCP, A2A | Parallel where the poster shows stage 1 | Shared context deadline |
| `cqrs-agent` | NEEV chat API | HTTPS, private endpoint, platform auth | A new model gateway, a public LLM | Sync, and only on a cache miss after rules fail | 400 ms. No retry on timeout |
| `cqrs-indexer` | NEEV embedding API | HTTPS, batched | Per-customer embed on the hot path | Async job | Job-level |
| `cqrs-agent` | Transaction-status API | Existing internal API, mTLS | BigQuery, logs | Sync | 250 ms. No retry. Unknown status means “do not pay again” |
| `cqrs-agent` | Business-rules API | Existing internal API, mTLS | A copy of the rules in CQRS | Sync | 200 ms. Stale snapshot if down |
| `cqrs-agent` | Postgres | SQL over private IP, pgx | A second store | Sync | 150 ms read, 300 ms write of the frozen sentence |
| `cqrs-agent` | Redis | RESP, TLS | Postgres for the hot cache | Sync | 20 ms. Miss continues |
| `cqrs-agent` | Pub/Sub | Publish ticket and feedback events | A2A to the worker | Async | Publish only after the customer sentence is committed |
| `cqrs-worker` | CRM, ITSM | Vendor HTTPS, OAuth client credentials, idempotency key | In the A2A request | Async, retry with jitter, max 5, then dead letter | 5 s per attempt |
| `cqrs-agent` | Log summary API, if the bank already has one | Internal API, gated | A BigQuery client in the agent | Sync only if the decision still needs it and time remains | Remainder of the 800 ms budget |
| `cqrs-admin` | Postgres, Redis | SQL, RESP | A2A | Sync, staff SSO | — |
| Engineer diagnosis | Existing observability stack | That stack’s UI | The CQRS A2A method | Out of band | — |

### 3.1 A2A, and only one A2A relationship

CQRS **exposes** one A2A agent. It does **not** call other agents.

Production shape:

- Agent card at `/.well-known/agent-card.json`, served only inside the mesh.
- One skill: resolve a customer issue for MB/NB (payment, login, feature, complaint). Inputs are the orchestrator’s task: authenticated customer reference, channel, journey id, correlation id, optional transaction id, masked utterance, locale. The orchestrator has already authenticated the customer. CQRS still checks that the transaction belongs to that customer before it reads status.
- Task method is the synchronous send. Do not hold an SSE stream open for RCA. If evidence is late, return a completed task with a safe sentence and finish the ticket on Pub/Sub.
- mTLS via Istio. The only authorized client principal is the orchestrator’s service account. A customer JWT is not presented to this port.
- Idempotency key is the A2A task id. A retry from the orchestrator returns the frozen sentence. It does not call NEEV again and it does not open a second ticket.
- Propagate `correlation_id`, `journey_id`, and W3C `traceparent` on the task metadata.

### 3.2 MCP — do not add it

MCP is a tool protocol. The orchestrator already chose A2A to reach this agent. Adding an MCP server in front of the same behaviour creates a second identity, a second schema, and a second timeout.

| Question | Answer |
|---|---|
| Does CQRS expose MCP tools? | No |
| Does CQRS call MCP servers? | No |
| When would that change? | Only if a tool is owned by another team, used by several agents, and that team publishes MCP rather than an API. Transaction status, rules, CRM, and NEEV are APIs. Keep them as APIs. |

In-process ports (`StatusPort`, `RulesPort`, `PatternPort`, `NeevPort`) are the tools. They are Go interfaces with a fake in tests. They are not network tools.

### 3.3 NEEV

Call the **governance endpoint**, not a raw model endpoint. That layer already enforces cost, allow-listed models, and responsible-AI filters. CQRS adds a local guard so a defect cannot ignore the platform:

| Call | When | Cap |
|---|---|---|
| Chat API | Free-text intent only after the in-process classifier is below threshold, or an approved paraphrase flag is on and the exact cache misses | 256 input / 32 output for classify. 200 dynamic / 120 output for paraphrase. `temperature=0`. One repair, then the template |
| Embedding API | Indexer only, and only when the chunk hash is new | Batch. Never on the A2A request |

Do not send logs, account numbers, or the raw error body. Do not log the prompt or the completion. Store model id, prompt version, and token counts.

Cache key: `sha256(model | prompt version | canonical input)` in Redis. A hit costs zero tokens.

Daily token ceiling in Redis. At 100% the agent returns the approved template and does not call chat. NEEV’s own ceiling remains the commercial control. The local ceiling is the blast-radius control.

---

## 4. What runs inside `cqrs-agent`

Mapped to the poster and to the resolution-flow diagram. Each row is a package.

| Package | Poster / flow stage | Work | Calls the network? |
|---|---|---|---|
| `a2a` | Orchestrator handoff | Validate task, authorize orchestrator, idempotency, write the frozen reply | Postgres, Redis |
| `intent` | Intent classification, NLP, issue-type classifier | Catalogue and rules first. In-process classifier second. NEEV chat last | Rules API. NEEV only on the miss path |
| `context` | Context builder | Profile facts required for the decision, from the rules/status response. Not a CRM browse | Status API, rules API |
| `health` | Service health check | Read Redis. A single leader refreshes Redis every 15 s from the existing health feed | Redis, and one poller outbound |
| `patterns` | Known error pattern engine | pgvector k-NN over sanitised patterns | Postgres |
| `evidence` | Log summarization, stages 4–6 of the flow | Read the local fingerprint row. Call a log API only if the RCA gate says the cause is still unknown and time remains | Optional log API. **No BigQuery client** |
| `decision` | Resolution decision engine, functional vs technical, known vs unknown | Pure function over the struct the packages returned | None |
| `compose` | Customer output | Approved template, locale fallback, forbidden-term check | NEEV paraphrase only if flagged |
| `money` | Payment modules on the flow | Status before any retry sentence | Status API |
| `outbox` | Ticketing | Insert the outbox row in the same transaction as the frozen sentence | Postgres. Worker does CRM |

Parallelism: `errgroup` starts intent, context, health, and pattern search together. Decision waits until they finish or the 800 ms budget hits. A late dependency is `UNKNOWN` for that signal, not a failed task. The customer still gets a safe sentence.

Payment rule, unchanged: `shouldRetry=true` only when the status API says the debit did not happen. Pending, deemed, reversed, success, and a status-API error never advise a second payment.

---

## 5. Data plane

| Store | Holds | Does not hold |
|---|---|---|
| Cloud SQL PostgreSQL + pgvector | Resolutions, frozen customer sentence, templates, catalogue, fingerprints, runbook chunks, embeddings (768-d, HNSW), outbox, audit | Raw logs, prompts, payment bodies |
| Memorystore | A2A idempotency, NEEV exact cache, health snapshot, rate and token counters | A system of record |
| Pub/Sub | `cqrs.ticket.requested`, `cqrs.feedback.received`. 8 KB max. Retention 1 day. Dead letter after 5 | Log payloads |
| BigQuery | Not in this agent’s IAM | — |
| GCS | Audit archive after 180 days, CMEK | Hot path |

One database. Schema `cqrs`. The admin deployment uses a role that can write templates. The agent role can insert resolutions and read templates. The worker role can update ticket references. The indexer role can write embeddings.

---

## 6. Why this is the cost and volume shape

At 1.5 crore logins a day, CQRS must not do work proportional to logins. It does work proportional to **orchestrator routes**.

| Design | Effect |
|---|---|
| One hot-path process | One connection pool to Postgres and Redis, one NEEV client, one trace. Seven services would be seven pools and seven cold starts on Autopilot |
| Rules before NEEV | Most issues are catalogue hits (insufficient balance, limits, known technical). Chat tokens stay on the long tail |
| Embeddings off the request | The embedding API is the silent cost if called per question |
| Redis health, not live Finacle | A health check per request against core, at issue volume, is both load on core and a latency risk |
| No BigQuery on the request | A warehouse scan cannot meet 800 ms and cannot be cost-capped by the agent team once it is in the binary |
| Ticket async | CRM outages do not pin orchestrator threads |
| Indexer as a Job | Zero CPU when runbooks are unchanged |
| NEEV governance endpoint | Commercial quota lives in one place. Local caps stop a loop |

Illustrative identity only. Rates come from the NEEV price card and GCP billing export. They are not filled in here.

```text
daily_cost =
    agent_vcpu_hour * price_vcpu
  + worker_vcpu_hour * price_vcpu
  + admin_vcpu_hour * price_vcpu
  + sql_vcpu_hour * price_sql
  + redis_gb_hour * price_redis
  + chat_calls * (input_tokens * rate_in + output_tokens * rate_out) * (1 - cache_hit)
  + embed_tokens_batch * rate_embed
  + crm_cases * cost_per_case
```

`chat_calls` should be a small fraction of A2A tasks. If it tracks task volume, the classifier or the cache is wrong. Alert on that ratio.

---

## 7. Security boundaries

| Surface | Who can call | Check |
|---|---|---|
| A2A port | Orchestrator service account only | Istio AuthorizationPolicy. Task customer reference is an opaque id issued by the orchestrator, not a customer-typed account number |
| Transaction read | `cqrs-agent` | Status API is called with that customer reference **and** the transaction id. Mismatch is a refusal, not an empty RCA |
| Admin | Staff SSO, role `approver` for template publish | Not on the A2A host, not the same Kubernetes Service |
| NEEV | `cqrs-agent` and `cqrs-indexer` identities | Separate quotas if NEEV supports it, so a batch embed cannot starve chat |
| Data access audit logs | Workload `DATA_READ` off | Admin Activity stays on. A predict log that stores the prompt stays off |

The sentence shown to the customer is inserted once. A template rollback does not update it. The worker may attach a CRM reference. It may not change the sentence.

---

## 8. Reliability

| Dependency down | Customer still gets | What is not done |
|---|---|---|
| NEEV | Approved template | Paraphrase, free-text classify (falls through to UNKNOWN) |
| Rules API | Last snapshot, or UNKNOWN | A made-up business reason |
| Status API | “Do not pay again” | A retry instruction |
| Redis | The request, without cache | Idempotency falls through to the Postgres unique key |
| Postgres | Nothing. Task fails, readiness fails | An unaudited answer |
| CRM | The sentence and a provisional reference | A silent drop. The outbox retries |
| Log API | A decision from catalogue, health, and patterns | A warehouse query |

Proposed targets, to be accepted by the business: A2A success 99.95% monthly excluding orchestrator faults; read-model P95 under 800 ms on the catalogue path; task P95 under 2.5 s when a status read is included; zero replies that set retry when the debit is pending or unknown.

Multi-zone on Autopilot. Pod disruption budget. Cloud SQL regional HA. Redis standard tier with a replica. Region loss is the platform’s active-passive pattern. The agent does not call NEEV from a standby that is not receiving orchestrator traffic.

---

## 9. Build order

| Phase | Ships | Not yet |
|---|---|---|
| 1 | `cqrs-agent` with A2A, catalogue, templates, Postgres, frozen sentence, orchestrator mTLS | NEEV, tickets |
| 2 | Status API and the payment rule. Redis health cache | Log API |
| 3 | Worker, CRM/ITSM, idempotent outbox, complaint clock | Learning |
| 4 | NEEV chat on the miss path, with caps and cache. Indexer and pgvector for known patterns | Paraphrase flag stays off |
| 5 | Admin, kill switch, feedback topic, cost dashboards | — |

Each phase is callable by the orchestrator. Later phases must not add a service to the hot path.

---

## 10. Decision log

| Decision | Choice | Rejected |
|---|---|---|
| How many services CQRS deploys | 4 workloads. **Withdrawn 28 Oct.** The build list is 17 phase-1 workloads in `CQRS-MCP-Microservice-Architecture.md` | One deployment per poster box. A single binary that also runs admin and CRM retries |
| How the orchestrator reaches CQRS | A2A, mTLS, one skill | MCP, a public REST API, gRPC exposed to channels |
| How packages talk | In-process | A2A or MCP inside the agent |
| How models are called | NEEV chat and embedding APIs, governance endpoint | A CQRS-owned model gateway, Vertex from this agent, embeddings on the request |
| Where vectors live | pgvector on the same Cloud SQL | A separate vector product on day one |
| Where logs are queried | They are not, on this path | BigQuery in `cqrs-agent` |
| Other product agents | Left to their teams | CQRS calling FD, loan, or card agents to “complete” a journey |
