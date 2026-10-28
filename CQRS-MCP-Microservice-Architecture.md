# CQR — microservice architecture for the Prasad review

**High-level design. 28 October 2026 alignment with Aditi, Indrakumar, Shahanas, Kavita, Rohit, and Kalpit.**

| Field | Value |
|---|---|
| Application | CQR — Customer Query Resolution. A new application. |
| Review | Internal review early next week, then Prasad Hebbar. |
| Phase 1 | CRM calls CQR. Response returns to CRM. Internal use. |
| Phase 2 | Same backend exposed through AI Banking, plus a custom UI. About 30 lakh customers are on AI Banking, so the custom UI is required for the rest. |
| Language | Go on GKE Autopilot |
| Data | Cloud SQL PostgreSQL + pgvector. Memorystore Redis. |
| Models | NEEV chat API and NEEV embedding API, through NEEV’s governance and cost layer. CQR does not host a model. |
| Logs | Mobile Banking and Net Banking through **one** MCP tool. The tool’s backend is Drishti. |
| Scale baseline | 5.5 crore customers, 1.5 crore daily logins. CQR is invoked for issues that CRM or the orchestrator route here, not for every login. “10 million daily journeys” is a platform figure, not a CQR request rate. |

This document replaces the earlier “four workloads, no MCP” deploy count. The meeting fixed the chain: **front end → orchestration → agent → MCP → tools and databases.**

---

## 1. What we will build, and what we will not

The copied draft that says “13 services”, then “15 + 4 = 19”, then “13” again is not buildable as written. It rebuilds platforms the bank already has, and it states latency and rupee figures that were not measured. This HLD keeps the agreed chain and the independent scale, and it refuses those extras.

| Build | Count | What |
|---|---|---|
| Phase 1, CQR-owned | **14** | 13 services + 1 scheduled job |
| Phase 2, add | **1** | Notification service |
| **Phase 2 total** | **15** | |
| MCP servers | **1** | One server, many tools. Not one server per tool. |
| Agents inside CQR | **1** | `cqrs-agent`. FD, RD, deposits, fund transfer, statement, home loan, and credit card stay other applications. |

| Do not build | Why |
|---|---|
| Bank Entry Gateway, Cloud Armor edge, device-risk engine | Channel and AI Banking platforms. Phase 1 does not enter from the public app. |
| Bank-wide Agent Orchestrator that routes FD, RD, loans, cards | AI Banking already dispatches those. Phase 2, that orchestrator calls **our** orchestrator over A2A. |
| A second NEEV, a Vertex endpoint, or an “ML model serving” service | NEEV already serves chat and embeddings, with governance, quotas, and responsible-AI filters above the model. |
| A CQR IAM gateway | Istio, Workload Identity, and the bank IAM. |
| A log-ingestion platform or a BigQuery client in the request path | Drishti already holds MB and NB logs. CQR asks Drishti for a **summary**, through one MCP tool. |
| A separate “semantic search” service beside knowledge | pgvector is a query inside the knowledge service. A wrapper service adds a hop and no isolation benefit. |
| Jira as the ticket system | CRM is the phase-1 system of engagement. ServiceNow is the ITSM side, same connector. |

---

## 2. The chain

```text
Phase 1
  CRM  --HTTPS REST-->  cqrs-api  --gRPC mTLS-->  cqrs-orchestrator
                                                      |
                                                   gRPC mTLS
                                                      v
                                                 cqrs-agent
                                                      |
                                              MCP over HTTPS, mTLS
                                                      v
                                                  cqrs-mcp
                                                      |
                              gRPC mTLS to the tool owner (one hop)
                                                      v
                         intent, context, knowledge, evidence, health,
                         decision, guidance, tickets
                                                      |
                                              Postgres, Redis, Drishti, NEEV, CRM

Phase 2 adds
  Custom UI  --HTTPS-->  cqrs-api          (same API, customer audience)
  AI Banking orchestrator  --A2A mTLS-->  cqrs-orchestrator
  cqrs-notify  (push / SMS only when a human channel is required)
```

The agent has **no database credentials** and **no Drishti credentials**. It can only call MCP tools. MCP checks the tool against the intent and the caller, then calls the owning service. That is the AI Banking MCP-agent constraint, applied to a new application.

---

## 3. Diagram — who calls whom

```mermaid
flowchart TB
  subgraph P1["Phase 1 callers"]
    CRM["CRM"]
  end
  subgraph P2["Phase 2 callers"]
    UI["Custom UI"]
    AOS["AI Banking orchestrator"]
  end

  API["cqrs-api"]
  ORCH["cqrs-orchestrator"]
  AG["cqrs-agent"]
  MCP["cqrs-mcp"]

  subgraph TOOLS["Tool services"]
    direction LR
    INT["cqrs-intent"]
    CTX["cqrs-context"]
    KN["cqrs-knowledge"]
    EV["cqrs-evidence"]
    HL["cqrs-health"]
    DEC["cqrs-decision"]
    GD["cqrs-guidance"]
    TK["cqrs-tickets"]
  end

  subgraph DATA["State and platforms"]
    PG[("Cloud SQL Postgres + pgvector")]
    RD[("Memorystore")]
    NEEV["NEEV governance APIs"]
    DRI["Drishti"]
    CORE["Status, rules, Finacle reads"]
  end

  CRM -->|"REST"| API
  UI -->|"REST"| API
  AOS ==>|"A2A mTLS"| ORCH
  API -->|"gRPC"| ORCH
  ORCH -->|"gRPC"| AG
  AG -->|"MCP"| MCP
  MCP --> INT & CTX & KN & EV & HL & DEC & GD & TK
  INT --> NEEV
  GD --> NEEV
  KN --> PG
  DEC --> PG
  API --> PG
  HL --> RD
  EV --> DRI
  CTX --> CORE
  DEC --> CORE
  TK --> CRM
```

Solid arrows are synchronous. The thick arrow is A2A. Ticket creation is accepted synchronously as an outbox row and delivered asynchronously, so CRM latency does not sit inside the answer.

---

## 4. Service catalogue

Every row is a Go deployable unless noted. “Scale” is what drives HPA, not a promise of replica count.

### 4.1 Edge and control of the workflow

| Service | Does | Does not | Listens | Calls | State | Scale on | If it fails |
|---|---|---|---|---|---|---|---|
| `cqrs-api` | CRM and, in phase 2, custom-UI contract. Authn, schema, FPN required (`MBR` or `NB`), idempotency key, audit id | Device risk, bot scoring, routing to FD or loans | REST `/v1/cqr` | Orchestrator gRPC | Stateless. Writes nothing except the access audit via orchestrator | Request rate, p90 | 503 to CRM. No partial ticket |
| `cqrs-orchestrator` | Deadline, parallel tool plan, circuit breakers, joins results, persists the case | Free-text generation, SQL, Drishti | gRPC, and A2A in phase 2 | Agent gRPC, Postgres for the case row | Case and step state in Postgres | In-flight cases, p90 | Safe CRM text from the last committed step, or a held case |
| `cqrs-admin` | Templates, catalogue, kill switch, tool allow-list | Customer traffic | Internal HTTPS, SSO | Postgres, Redis | Config | None. Min 2 | Last published config remains |

### 4.2 Agent and MCP

| Service | Does | Does not | Listens | Calls | State | Scale on | If it fails |
|---|---|---|---|---|---|---|---|
| `cqrs-agent` | One resolution episode. Chooses tools, stops at the step cap, asks NEEV only through the MCP tool `neev.chat` | Direct SQL, direct Drishti, direct CRM, calling other bank agents | gRPC from orchestrator | MCP only | Stateless. Episode is the orchestrator’s row | In-flight episodes | Orchestrator returns the template for “we could not complete” and does not invent a cause |
| `cqrs-mcp` | MCP server. Tool list, JSON schema, authz, timeout, audit of every tool call. Routes `get_log_summary` for both MB and NB | Business rules, embeddings, ticket policy | MCP Streamable HTTP, mTLS, mesh only | gRPC to tool owners | Stateless | Tool-call rate | Agent receives a tool error and must finish from the tools that succeeded |

Step cap on the agent: **8 tool calls**, **one** `neev.chat`, **no tool may call the agent**. A second chat call is rejected by MCP.

### 4.3 Tools the MCP server is allowed to call

| Service | MCP tool | Does | Calls | Hot path |
|---|---|---|---|---|
| `cqrs-intent` | `classify_issue` | Catalogue and rules first. In-process classifier next. NEEV chat only if those miss | NEEV chat via the governance API, Redis cache | Yes |
| `cqrs-context` | `get_context` | Customer and transaction facts for **this** FPN and this customer reference. Ownership check on the transaction id | Existing status and profile APIs | Yes |
| `cqrs-knowledge` | `search_known_pattern` | HNSW search over sanitised patterns and runbook chunks | Postgres pgvector | Yes |
| `cqrs-evidence` | `get_log_summary` | One method, parameter `source=MB` or `NB`. Returns a summary object, never a raw page of logs | Drishti safe/summary API, byte-capped | Only if decision still needs it and budget remains |
| `cqrs-health` | `get_service_health` | Read the Redis snapshot. One leader refreshes it every 15 s | Redis, health feed | Yes, Redis only |
| `cqrs-decision` | `decide` | Deterministic. Guidance, ticket, escalation, or no action. Payment retry only when status is not debited | Rules snapshot, the tool results passed in. No NEEV | Yes |
| `cqrs-guidance` | `render_guidance` | Approved template for the audience (`STAFF` in phase 1, `CUSTOMER` in phase 2). Locale fallback | Postgres templates. NEEV only if paraphrase flag is on | Yes |
| `cqrs-tickets` | `propose_ticket` | Validate, dedup, write outbox. A second process in the same deployment publishes to CRM and ServiceNow | Postgres, then CRM REST | The propose call is short. Delivery is async |
| `cqrs-indexer` | none on MCP | Embed new or changed chunks. Skip unchanged hashes | NEEV embedding API, Postgres | **No.** CronJob |
| `cqrs-notify` | none in phase 1 | Phase 2 push and SMS, collapsed per incident | Bank notification API | Phase 2 |

`classify_issue` returning “home loan origination” or “open FD” does **not** cause CQR to call those agents. The orchestrator returns `OUT_OF_SCOPE` so AI Banking’s orchestrator can route the product journey. CQR’s scope is a failed or unclear servicing journey and the ticket that follows.

### 4.4 Why these are split, and why the others are not

Independent scale and independent failure are the only reasons to pay for another service.

| Split | Reason |
|---|---|
| API vs orchestrator | CRM and the custom UI need a stable REST contract. The workflow engine scales on in-flight cases and must not parse HTTP edge concerns. |
| Orchestrator vs agent | The agent is the only process with a model conversation. It can be capped, killed, and audited without stopping case persistence. |
| Agent vs MCP | The meeting constraint. The model process cannot hold DB or core credentials. |
| MCP vs each tool | A tool team can ship `cqrs-evidence` without redeploying the agent. MCP’s allow-list is the choke point. |
| Intent vs decision | Intent may call NEEV. Decision must stay deterministic and testable without a model. |
| Evidence vs knowledge | Drishti credentials and log-cost controls stay in one service. Vector search stays in another so a Drishti incident does not take down known-error lookup. |
| Tickets vs the rest | CRM rate limits and retries must not hold orchestrator threads. |
| Indexer as a job | Embedding is bursty and expensive. A Deployment would sit billed at idle. |
| Notify in phase 2 | Phase 1 answers inside the CRM session. SMS to a customer from an internal tool is a separate consent and cost decision. |

| Kept inside an existing service | Would have been a 16th service | Why it is not |
|---|---|---|
| Semantic search | “Semantic Search Service” | It is `search_known_pattern` in `cqrs-knowledge` |
| NEEV adapter | “ML Model Serving”, “Governance + Cost Manager” | NEEV’s governance layer. CQR still enforces a local token ceiling in MCP before the HTTP call |
| Log pipeline | “Log Ingestion Service” | Drishti and the bank OTEL pipeline |
| IAM | “Security Gateway” | Mesh and Workload Identity |
| Trace warehouse | “Analytics Telemetry Service” | Cloud Monitoring and a scheduled query. A service is justified only when a retraining job exists |

---

## 5. MCP tool contract

One server. Tools are JSON-RPC methods over Streamable HTTP, mesh mTLS, orchestrator and agent identities only. Stdio MCP is not used. These are separate pods.

Every tool request carries `case_id`, `correlation_id`, `fpn` (`MBR` or `NB`), `audience` (`STAFF` or `CUSTOMER`), and the customer reference **from the authenticated caller**, never a customer id typed into free text.

| Tool | Input | Output | MCP rejects when |
|---|---|---|---|
| `classify_issue` | Masked text, error code, module, fpn | `issue_type`, `module`, `confidence`, `source` (`CATALOG`, `RULES`, `LOCAL`, `NEEV`) | Text over the length cap, or an unmasked PAN or card |
| `get_context` | Transaction id, fpn | Status, debited flag, product facts needed for the template | Transaction not owned by the case’s customer |
| `search_known_pattern` | Module, error code, masked text | Top matches with scores and template ids | k > 5 |
| `get_service_health` | Module | `HEALTHY`, `DEGRADED`, `DOWN`, snapshot time | — |
| `get_log_summary` | correlation id, fpn, time window | Safe summary, byte count, grade | Window over 15 minutes, missing correlation id, or the decision service has not asked |
| `decide` | The four results above | `GUIDANCE`, `TICKET`, `ESCALATE`, `NO_ACTION`, `OUT_OF_SCOPE`. `should_retry` | Payment module and status is anything but `NOT_DEBITED`, if `should_retry` is true |
| `render_guidance` | Decision, template id, audience, locale | Frozen sentence, template version | Audience `CUSTOMER` and the template is not approved for customers |
| `propose_ticket` | Decision, consent flag, idempotency key | `proposed` or `deduped`, provisional reference | Consent required and missing. Phase 1 CRM session counts as the staff acting for the customer. The customer-facing consent flag is phase 2 |
| `neev.chat` | Operation, capped prompt id, variables | Structured JSON, token counts | Second call in the same case, or daily ceiling exhausted |

`get_log_summary` is the single log interface. `fpn=MBR` selects Mobile Banking logs. `fpn=NB` selects Net Banking logs. Callers do not get two APIs, two credentials, or a BigQuery job.

---

## 6. Phase 1 sequence — CRM

```mermaid
sequenceDiagram
  autonumber
  participant CRM as CRM
  participant API as cqrs-api
  participant OR as cqrs-orchestrator
  participant AG as cqrs-agent
  participant MCP as cqrs-mcp
  participant INT as intent
  participant CTX as context
  participant KN as knowledge
  participant HL as health
  participant DEC as decision
  participant GD as guidance
  participant TK as tickets

  CRM->>API: POST issue, FPN, correlation id, staff identity
  API->>OR: Open case
  OR->>AG: Run episode, deadline
  par Tool fan-out
    AG->>MCP: classify_issue
    MCP->>INT: gRPC
    INT-->>AG: issue type
  and
    AG->>MCP: get_context
    MCP->>CTX: gRPC
    CTX-->>AG: status and ownership
  and
    AG->>MCP: search_known_pattern
    MCP->>KN: gRPC
    KN-->>AG: matches
  and
    AG->>MCP: get_service_health
    MCP->>HL: gRPC
    HL-->>AG: snapshot
  end
  AG->>MCP: decide
  MCP->>DEC: gRPC
  DEC-->>AG: guidance or ticket
  opt Still unknown and time left
    AG->>MCP: get_log_summary source equals FPN
    MCP-->>AG: Drishti summary or skip
    AG->>MCP: decide again, once
  end
  AG->>MCP: render_guidance audience STAFF
  MCP->>GD: gRPC
  GD-->>AG: sentence and template version
  opt Ticket
    AG->>MCP: propose_ticket
    MCP->>TK: outbox
    TK-->>AG: provisional reference
  end
  AG-->>OR: Episode result
  OR-->>API: Case
  API-->>CRM: Sentence, category, reference
```

`get_log_summary` is not in the first parallel wave. Most CRM questions end on catalogue, status, and known pattern. Drishti is the expensive call, so it runs only after `decide` says the cause is still unknown.

## 7. Phase 2 sequence — customer

The same orchestrator, agent, and MCP. Two new doors:

- Custom UI uses `cqrs-api` with a customer session token issued by the channel, audience `CUSTOMER`.
- AI Banking’s orchestrator opens the case with A2A. It does not call MCP itself. CQR’s agent remains the only MCP client.

Customer sentences come from customer-approved templates. Staff sentences are not reused on that audience. Notify runs only after a ticket status change, and SMS is off unless compliance has switched it on.

---

## 8. Data

| Store | Who may connect | Contents |
|---|---|---|
| Cloud SQL `cqr` | api (no), orchestrator (cases), knowledge, decision (rules read), guidance (templates), tickets (outbox), admin, indexer | Cases, frozen sentence, templates, catalogue, patterns, embeddings, outbox, tool-audit index |
| Redis | intent cache, health, MCP token ceiling, idempotency | No system of record |
| Drishti | `cqrs-evidence` only | MB and NB logs. Not copied into CQR’s database |
| NEEV | intent, guidance, indexer, and only through URLs pinned in config | Chat and embeddings. Prompts are not stored in CQR |
| CRM / ServiceNow | `cqrs-tickets` only | Cases and incidents |

One Cloud SQL instance, HA, private IP, pgvector. HNSW on the pattern table. The agent deployment’s service account has **no** `cloudsql.client` role. MCP’s service account has **no** `cloudsql.client` role either. Only the tool services that own a table do.

Frozen sentence: `customer_message`, template id, and version are insert-only. A later template edit does not rewrite a case CRM has already shown.

FPN is stored on the case. A case opened with `MBR` does not read NB logs, and the reverse. The evidence service enforces that. MCP passes the case FPN and ignores a conflicting value in the tool arguments.

---

## 9. Communication standard

| Path | Protocol | Auth |
|---|---|---|
| CRM or custom UI → `cqrs-api` | HTTPS JSON | OAuth 2.0 client (CRM) or channel token (phase 2) |
| AI Banking orchestrator → `cqrs-orchestrator` | A2A, mTLS | Orchestrator principal only. Phase 2 |
| api → orchestrator, orchestrator → agent, MCP → tools | gRPC, mTLS, Istio | Workload Identity per service. AuthorizationPolicy names the caller |
| agent → MCP | MCP Streamable HTTP, mTLS | Agent principal only |
| intent / guidance / indexer → NEEV | HTTPS to the governance host | Separate quota for chat and for batch embed |
| evidence → Drishti | Existing Drishti API, mTLS | Evidence principal only |
| tickets → CRM, ServiceNow | HTTPS, OAuth client credentials | Idempotency key, max 5 retries, dead letter |
| Domain events | Pub/Sub, 8 KB, 1 day retention | Ticket delivery and feedback. Not logs |

Internal deadlines, so the CRM call can still return:

| Step | Budget |
|---|---|
| API overhead | 30 ms |
| Parallel tools, first wave | 400 ms |
| Optional log summary | 300 ms, skipped if the first wave already decided |
| Decision + render | 80 ms |
| NEEV chat, only on a miss | 400 ms, and it replaces the log call if both will not fit |
| **CRM synchronous budget** | **1.2 s** then a completed answer, or a case id the CRM can poll |
| Poster read-model target | 800 ms for the parallel wave when NEEV and Drishti are not called |

The “under 800 ms” and “40–60% faster” lines in the copied deck are not measured baselines. The 800 ms figure is the parallel-wave budget we will test. We will not quote a percentage improvement until that test exists.

---

## 10. Cost controls

No monthly rupee estimate is in this HLD. A number without a measured CQR request rate and the NEEV price card would be fiction. The controls are:

| Driver | Control |
|---|---|
| NEEV chat | Catalogue and local classifier first. One call per case. Redis exact cache. MCP daily ceiling. Embeddings forbidden on this path |
| NEEV embed | Indexer, content hash, batch |
| Drishti / logs | Not in the first parallel wave. Summary only. Same tool for MB and NB. No BigQuery role on any CQR service account |
| Postgres | Cases and vectors only. No log table. pgvector in this instance, not a second vector product |
| GKE | Autopilot. HPA on CPU and p90 for the hot services, on Pub/Sub backlog for tickets. Indexer is a CronJob. Notify is not deployed in phase 1 |
| CRM | Dedup and a worker, so a traffic spike cannot open one ticket per retry |
| Cache | Health and NEEV responses in Redis. A miss never fails the case, except idempotency, which falls through to the Postgres unique key |

Phase 0 measurement, before anyone signs a budget: CRM issues per day routed to CQR, fraction that miss the catalogue, fraction that call Drishti, tokens per chat call, indexer tokens per week.

---

## 11. Security

| Rule | Implementation |
|---|---|
| Customer id in the utterance is not an identity | `cqrs-api` takes the customer reference from the CRM payload’s authenticated customer, or from the channel token. Tool arguments cannot override it |
| Transaction id is not proof of ownership | `get_context` checks the pair. Mismatch is a tool error, not an empty RCA |
| Agent cannot widen a query | MCP drops `get_log_summary` unless `decide` returned unknown, and it forces `source` to the case FPN |
| Staff vs customer text | `audience` is set by the door (CRM = `STAFF`, custom UI and A2A customer session = `CUSTOMER`). The agent cannot switch it |
| Secrets | Secret Manager CSI. NEEV secret on intent, guidance, and indexer only |
| Audit | Every MCP tool call: case id, tool, latency, token count, allow or deny. No prompt body |
| Data access logs | Workload `DATA_READ` off. Admin Activity on |

---

## 12. Delivery plan for the review

| Slice | Demo | Services that must exist |
|---|---|---|
| A — CRM in, template out | CRM POST returns a catalogue sentence for a known error code. FPN stored. No model, no logs | api, orchestrator, agent, mcp, intent, decision, guidance |
| B — status and money | A pending UPI does not say “retry” | context |
| C — known pattern | pgvector hit changes the template | knowledge, indexer |
| D — health | Redis snapshot changes the decision when a channel is down | health |
| E — logs | One tool, MB and NB, Drishti summary only when still unknown | evidence |
| F — ticket | Deduped CRM reference on the same response or a poll | tickets |
| G — phase 2 doors | Custom UI and A2A from AI Banking, customer templates, notify flag off | notify remains dark |

Internal review is slices A–C. Prasad review should see the diagram, the service table, and a walkthrough of A and B. D–F can be the following increment if Drishti and CRM contracts are still open. Aditi and Shahanas own the CRM and AI Banking feasibility in parallel. Indra’s microservice model is this catalogue.

---

## 13. Decisions for the room

| # | Decision |
|---|---|
| 1 | CQR is a new application. It consumes AI Banking’s orchestrator in phase 2. It does not fork that orchestrator, the intent service of AI Banking, or NEEV. |
| 2 | Fourteen phase-1 workloads, one MCP server, one agent. Fifteen when notifications are switched on. |
| 3 | The agent calls MCP and nothing else. MCP calls tools over gRPC. Tools call Postgres, Redis, Drishti, NEEV, and CRM. |
| 4 | MB and NB logs are `get_log_summary` with an FPN parameter. |
| 5 | Product agents are out of scope. An origination intent returns `OUT_OF_SCOPE`. |
| 6 | We will not publish a rupee run-cost or a “40–60%” latency claim until the phase-0 counts exist. |

Open items to close with Aditi, Shahanas, and Indra before build slice E: the Drishti summary contract, the CRM idempotency contract, and which identity AI Banking will present on the A2A call.
