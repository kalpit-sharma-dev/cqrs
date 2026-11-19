# CQRS agent — production service topology

**Decision record.** What the CQRS team deploys on GCP, and how each hop communicates. Aligned to HLD v1.3 (DD-19, DD-20, DD-21) and LLD v1.3.

| Field | Value |
|---|---|
| Status | Current. The earlier four-workload draft is withdrawn. |
| Language | Go |
| Data | Cloud SQL for PostgreSQL with pgvector. Memorystore Redis. |
| Models | NEEV chat API and NEEV embedding API only. Governance and cost sit in NEEV, above the model. CQRS does not host a model. |
| Place in the estate | One agent among FD, RD, Deposits, Fund Transfer, Statement, Home Loan, Credit Card, and others. CQRS does not implement those products. |
| Scale used for sizing | 5 crore customers, 2 crore daily logins. CQRS is invoked only when the customer, the channel failure event, or CRM routes an issue here, not on every login. Resolution chain sized to 500 requests/s. |

---

## 1. The number

**17 phase-1 workloads. One MCP server. One CQR agent.** `cqrs-notify` is the eighteenth, and only in release 2. The poster’s “33 microservices” is the whole bank agent estate. It is not this build list. The CQR list is HLD §9.4 and LLD §2.

The chain is CRM or the SDK, then `cqrs-api`, then `cqrs-orchestrator`, then `cqrs-agent`, then `cqrs-mcp`, then the tool service. Release 2 also allows the AI Banking orchestrator to call `cqrs-orchestrator` over A2A.

What stays one process, on purpose: the RCA gate and the rules adapter live in `cqrs-decision`. Intake lives in `cqrs-orchestrator`. Neev credentials live only on `cqrs-model-gateway`.

**One** Cloud SQL PostgreSQL instance (HA, private IP, pgvector). **One** Memorystore Redis. **One** Pub/Sub topic set. No second vector database. No second cluster.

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
| AI Banking orchestrator | `cqrs-orchestrator` | **A2A over mTLS**, release 2 | MCP from the bank orchestrator, public REST | Sync task. HLD §17.2 budgets | Functional 1.5 s, known technical 2.5 s, with RCA 6 s |
| `cqrs-api` | `cqrs-orchestrator`, then `cqrs-agent` | gRPC, mTLS | A2A inside CQR | Sync | Same budgets |
| `cqrs-agent` | `cqrs-mcp` | MCP Streamable HTTP, mTLS | In-process tools, stdio, a second MCP server | Sync, 3 iterations | Inside the HLD budget |
| `cqrs-mcp` | Tool services | gRPC, mTLS | A2A between tools | Parallel in one iteration | Per-tool budget in LLD §2 |
| `cqrs-model-gateway` | Neev chat and embedding APIs | HTTPS, private endpoint | A call from the agent, a public LLM | Sync, and only on a cache miss after rules fail | Classify 400 ms inside the 1.2 s paraphrase cap. No retry on timeout |
| `cqrs-indexer` | `cqrs-model-gateway` | gRPC, then the gateway batches embeddings | Per-customer embed on the hot path. A Neev credential on the indexer | Async job | Job-level |
| `cqrs-context` | Transaction-status API | Existing internal API, mTLS | BigQuery, logs, a call from the agent | Sync | 250 ms. No retry. Unknown status means do not pay again |
| `cqrs-decision` | Business-rules API | Existing internal API, mTLS | A copy of the rules in CQR | Sync | 200 ms. Stale snapshot if down |
| `cqrs-orchestrator` | Postgres | SQL over private IP, pgx | A second store. A connection from the agent | Sync | 150 ms read, 300 ms write of the frozen sentence |
| `cqrs-health` | Redis | RESP, TLS | Postgres for the hot cache | Sync | 20 ms. Miss continues |
| `cqrs-tickets` | Pub/Sub, then CRM and ServiceNow | Outbox, then vendor HTTPS | A ticket call inside the agent | Async, retry with jitter, max 5, then dead letter | 5 s per attempt |
| `cqrs-evidence` | Drishti Safe API | Existing contract, mTLS | A BigQuery client. A call unless the gate returned run | Sync only inside the 2.5 s budget, else async | HLD §17.2 |
| `cqrs-admin` | Postgres, Redis | SQL, RESP | A2A | Sync, staff SSO | — |
| Engineer diagnosis | Existing observability stack | That stack’s UI | The CQRS A2A method | Out of band | — |

### 3.1 A2A, and only one A2A relationship

CQR **exposes** one A2A server, on `cqrs-orchestrator`. It does **not** call other agents. `cqrs-agent` is not the A2A listener.

Production shape:

- Agent card at `/.well-known/agent-card.json` on the orchestrator, served only inside the mesh.
- One skill: resolve a customer issue for MB/NB (payment, login, feature, complaint). Inputs are the bank orchestrator’s task: authenticated customer reference, channel, FPN, journey id, correlation id, optional transaction id, masked utterance, locale. CQR still checks that the transaction belongs to that customer before it reads status.
- Task method is the synchronous send. Do not hold an SSE stream open for RCA. If evidence is late, return a completed task with a safe sentence and finish the ticket on Pub/Sub.
- mTLS via Istio. The only authorized client principal is the AI Banking orchestrator’s service account. A customer JWT is not presented to this port.
- Idempotency key is the A2A task id. A retry returns the frozen sentence. It does not call Neev again and it does not open a second ticket.
- Propagate `correlation_id`, `journey_id`, and W3C `traceparent` on the task metadata.

### 3.2 MCP — one server, fixed tools

`cqrs-agent` is the only MCP client. `cqrs-mcp` is the only MCP server. Tools are the HLD §10.5 catalogue. The agent cannot add one at runtime. Transaction status, rules, Drishti, and Neev stay APIs behind the tool services. They are not separate MCP servers.

| Question | Answer |
|---|---|
| Does CQR expose MCP? | Yes. One server, mesh only |
| Who is the client? | `cqrs-agent` only |
| What is not MCP? | CRM to `cqrs-api` (HTTPS). AI Banking orchestrator to `cqrs-orchestrator` (A2A). MCP to tools (gRPC). Model gateway to Neev (HTTPS) |

Go interfaces (`StatusPort`, `RulesPort`, `PatternPort`, `NeevPort`) remain the test fakes. In production each interface is an MCP client call.

### 3.3 NEEV

`cqrs-model-gateway` calls the **governance endpoint**, not a raw model endpoint. That layer already enforces cost, allow-listed models, and responsible-AI filters. The gateway adds a local guard so a defect cannot ignore the platform:

| Call | When | Cap |
|---|---|---|
| Chat API | Free-text intent only after the in-process classifier is below threshold, or an approved paraphrase flag is on and the exact cache misses | 256 input / 32 output for classify. 200 dynamic / 120 output for paraphrase. `temperature=0`. One repair, then the template |
| Embedding API | Indexer only, and only when the chunk hash is new | Batch. Never on the A2A request |

Do not send logs, account numbers, or the raw error body. Do not log the prompt or the completion. Store model id, prompt version, and token counts.

Cache key: `sha256(model | prompt version | canonical input)` in Redis. A hit costs zero tokens.

Daily token ceiling in Redis, enforced by the model gateway. At 100% the gateway returns `BUDGET_EXHAUSTED` and guidance uses the approved template. Neev’s own ceiling remains the commercial control. The local ceiling is the blast-radius control.

---

## 4. What each hot-path service does

Mapped to the resolution-flow stages. Names match HLD §9.4.

| Service | Stage | Work | Calls |
|---|---|---|---|
| `cqrs-orchestrator` | Intake | Validate the task, F7 short-circuit, idempotency, frozen sentence | Postgres, Redis, then the agent |
| `cqrs-agent` | Resolution loop | Choose tools. Three iterations. No credentials for SQL, Drishti, or Neev | MCP only |
| `cqrs-mcp` | Tool router | Allow-list, FPN lock, audit | gRPC to the owner |
| `cqrs-intent` | Intent | Catalogue, then in-process classifier, then Neev on a miss | Model gateway |
| `cqrs-context` | Context and money | Ownership check. Status before any retry sentence | Status API |
| `cqrs-health` | Health | Redis snapshot. One leader refreshes it every 15 s | Redis |
| `cqrs-knowledge` | Known pattern | pgvector over sanitised patterns | Postgres |
| `cqrs-decision` | Functional vs technical, gate | Rules adapter and C1–C7 / F1–F7 | Rules API |
| `cqrs-evidence` | Safe RCA | `get_safe_rca` only when the gate returns run. FPN selects MB or NB | Drishti Safe API. No BigQuery client |
| `cqrs-guidance` | Customer output | Template, locale, forbidden-term check, frozen sentence | Model gateway only if paraphrase is flagged |
| `cqrs-tickets` | Ticketing | Outbox in the same transaction as the frozen sentence | CRM and ServiceNow, async |
| `cqrs-model-gateway` | Neev | The only Neev credential | Neev governance HTTPS |

MCP starts intent, context, health, and pattern search together. Decision waits until they finish or the budget hits. A late dependency is `UNKNOWN` for that signal. The caller still gets a safe sentence.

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

At 2 crore logins a day, CQRS must not do work proportional to logins. It does work proportional to **help requests**. Login, splash, balance, and payment submit do not call this agent.

| Design | Effect |
|---|---|
| Agent holds no pools | Postgres, Redis, Drishti, and Neev pools sit on the service that owns them. The agent process cannot open those connections |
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
| Transaction read | `cqrs-context` | Status API is called with that customer reference and the transaction id. Mismatch is a refusal, not an empty RCA |
| Admin | Staff SSO, role `approver` for template publish | Not on the A2A host, not the same Kubernetes Service |
| Neev | `cqrs-model-gateway` only | Separate quotas for chat and batch embed, so a batch embed cannot starve chat |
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
| 1 | `cqrs-api`, orchestrator, agent, MCP, intent, decision, guidance, model-gateway stub. CRM caller. Frozen sentence | Neev production key, tickets |
| 2 | `cqrs-context` and the payment rule. `cqrs-health` | Drishti |
| 3 | `cqrs-tickets`, outbox, complaint clock | Learning |
| 4 | Model gateway live on the miss path. `cqrs-indexer` and `cqrs-knowledge` | Paraphrase flag stays off |
| 5 | `cqrs-evidence` behind the gate. `cqrs-projections`. `cqrs-learning`. Admin kill switch | `cqrs-notify` until release 2 |

HLD §24 is the capability exit criteria. Later phases must not give the agent a database or a Neev credential.

---

## 10. Decision log

| Decision | Choice | Rejected |
|---|---|---|
| How many services CQR deploys | 17 phase-1 workloads, HLD §9.4 | Four workloads in one hot path. One deployment per poster box |
| How AI Banking reaches CQR | A2A to `cqrs-orchestrator`, release 2, one skill | MCP from the bank orchestrator. A public REST API on the agent |
| How the agent reaches tools | One MCP server, then gRPC | In-process tools as the production path. One MCP server per tool |
| How models are called | `cqrs-model-gateway` to the Neev governance endpoint | Neev credentials on the agent. Vertex from this application. Embeddings on the request |
| Where vectors live | pgvector on the same Cloud SQL | A separate vector product on day one |
| Where logs are queried | Drishti Safe API, and only when the gate returns run | BigQuery in `cqrs-agent` or `cqrs-evidence` |
| Other product agents | Left to their teams | CQR calling FD, loan, or card agents to complete a journey |
