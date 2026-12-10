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
| Scale baseline | 5 crore customers, 2 crore daily logins. CQR is invoked for a help request, a channel failure event, or a CRM route, not for every login. Resolution chain sized to 500 requests/s. The 100,000 requests/s figure is the banner cache. |

The 28 October meeting fixed the chain: **front end → orchestration → agent → MCP → tools and databases.** That chain is now DD-19, DD-20, and DD-21 in `CQRS-HLD.md` v1.3, the service catalogue in `CQRS-LLD.md` v1.3, and the diagrams in `CQRS-E2E-Architecture.md` v1.1. This file is the same map, written as the review note. What each service does, in language for product and for developers, is `CQRS-Service-Guide.md`.

---

## 0. Documents on this branch, and what still binds

The first draft of this file was written from the meeting notes. It had not been checked, line by line, against the documents already on the branch. This revision is that check.

| Document | What this file takes from it |
|---|---|
| `CQRS-HLD.md` v1.3 | Binding product design. Principles P1–P10. Decisions DD-01 to DD-21. RCA gate C1–C7 and suppressors F1–F7. Cases A–D. Payment rule DD-17. Frozen sentence and grievance clock DD-18. The MCP chain is DD-19. Query and command planes. P95 budgets in §17.2. Cost model in §20. Capability phases in §24. |
| `CQRS-LLD.md` v1.3 | APIs, DDL, Redis keys, Pub/Sub events, state machines, Go module layout, forbidden-term tests. LLD §2 is the same 17-workload catalogue as HLD §9.4. |
| `CQRS-E2E-Architecture.md` v1.1 | Data contracts, trust boundaries, walkthroughs, threat model. §13.2 now states the MCP and A2A hops. §13.3 abuse controls stay: step cap, no tool calls the parent, ownership check, schema-or-discard. |
| `CQRS-Resolution-Flow.md` | The ten poster stages. Each stage has an owner in the map below. |
| `HDFC-CQRS-Agentic-Architecture.md` | Poster transcription. Entry gateway, bank orchestrator, FD, RD, deposits, fund transfer, statement, NEEV, and the GCP boxes are estate context. CQR does not build them. |
| `CQRS-Agent-Service-Topology.md` | Communication matrix and estate boundary, updated to the 17 workloads. |
| `TJSA-Golang-Implementation-Plan.md` and `Autonomous-Banking-AI-Agent-BRD-PRD-HLD-LLD-Blueprint.md` | Wider autonomous-banking plan (different volume, an action registry, a graph store). Background only. CQR v1 still does not write to core banking. That plan is not a second CQR service list. |
| `README.md` | Repository title. No design content. |
| `WhatsApp Image 2026-10-22 at 3.34.18 PM (1).pdf` | Source image already transcribed into the HLD and the resolution-flow note. |

Two earlier lines are withdrawn because the meeting decided otherwise:

Those two lines used to live in E2E §13.2 and in the topology note. Both files now state DD-19: one MCP server, and A2A only from the AI Banking orchestrator in release 2. Tool discovery at runtime stays forbidden (DD-06).

### 0.1 Where each existing component goes

| Already specified | Deployable in this file | What must not be lost |
|---|---|---|
| `cqrs-gateway` | `cqrs-api` | `/v1/cqrs/q/**` and `/v1/cqrs/c/**` (DD-04). Masking, rate limit, correlation id required. Device risk and bot scoring stay on the bank edge. |
| `cqrs-intake` | `cqrs-orchestrator` | Persist masked request, dedup, F7 cache short-circuit. |
| `cqrs-intent` | `cqrs-intent` | Catalogue, then rules, then fingerprint, then in-process classifier, then Neev. Neev is reached only through `cqrs-model-gateway`. |
| Context and transaction status | `cqrs-context` | Ownership check. DD-17 status read before any payment advice. |
| `cqrs-resolution` | `cqrs-orchestrator` plus `cqrs-agent` | Bounded loop. **Three iterations**, parallel tools inside one iteration. The loop calls tools. It does not call Neev on each iteration. |
| MCP, required by the meeting | `cqrs-mcp` | Fixed tool list from HLD §10.5. The agent cannot add a tool. |
| `cqrs-rca-gate` | Code and tests inside `cqrs-decision` | C1–C7 and F1–F7. A 20 ms gate is not its own network hop. |
| `cqrs-rules` | Adapter inside `cqrs-decision` | Existing MB/NB rules service. CQR does not copy the rule book. |
| Safe RCA client | `cqrs-evidence` | One tool for Mobile Banking and Net Banking, selected by FPN. |
| `drishti-safe-api` | Drishti, not a CQR deployment | DD-02. Sanitiser sits on the Drishti side. Fail closed on schema or forbidden-term failure. |
| `cqrs-knowledge` | `cqrs-knowledge` | Sanitised chunks and fingerprints only. pgvector (DD-08). |
| `cqrs-explain` | `cqrs-guidance` | Template first. Forbidden-term list. Locale fallback. Frozen sentence (DD-18). |
| `model-gateway` | `cqrs-model-gateway` | DD-11 and DD-15. The only process with a Neev credential. |
| `cqrs-ticket` | `cqrs-tickets` | DD-09, DD-10, DD-13, DD-14. Outbox, HITL queue, CRM and ServiceNow. |
| `cqrs-learning` | `cqrs-learning` | Async. Unknown becomes known only after HITL approval. |
| `cqrs-projection-workers` | `cqrs-projections` | The only BigQuery identity. Summary tables, partition prune, `maximum_bytes_billed`. Never raw logs. |
| Embedding job | `cqrs-indexer` | Batch embed through the model gateway. Content hash. |
| `cqrs-admin` | `cqrs-admin` | Catalogue, templates, flags, kill switch, banner, HITL console API. |
| CQR Assistant SDK | Phase-2 client, not a service | MB and NB. HLD §10.1. |
| Customer push / SMS | `cqrs-notify`, phase 2 | Off in the CRM-only release. |

---

## 1. What we will build, and what we will not

The copied draft that says “13 services”, then “15 + 4 = 19”, then “13” again is not buildable as written. It rebuilds platforms the bank already has. The HLD and LLD already name the real components. Counted as deployables, after the meeting’s split of orchestrator, agent, and MCP, the build is:

| Build | Count | What |
|---|---|---|
| Phase 1, CQR-owned | **17** | 15 services + the projection job + the embedding job |
| Phase 2, add | **1** | `cqrs-notify` |
| Phase 2 client, not a service | SDK | CQR Assistant in MB and NB |
| **Phase 2 services** | **18** | |
| MCP servers | **1** | One server, many tools. Not one server per tool. |
| Agents inside CQR | **1** | `cqrs-agent`. FD, RD, deposits, fund transfer, statement, home loan, and credit card stay other applications. |

An earlier pass of this note said 14. That count left out `cqrs-model-gateway`, `cqrs-learning`, and `cqrs-projections`, which the HLD and LLD already require. Seventeen is the corrected phase-1 number.

| Do not build | Why |
|---|---|
| Bank Entry Gateway, Cloud Armor edge, device-risk engine | Channel and AI Banking platforms. Phase 1 does not enter from the public app. HLD §10.1 still has a CQR Assistant SDK for phase 2, behind that edge. |
| Bank-wide Agent Orchestrator that routes FD, RD, loans, cards | AI Banking already dispatches those. Phase 2, that orchestrator calls **our** orchestrator over A2A. |
| A second NEEV, a Vertex endpoint, or an “ML model serving” platform | NEEV already serves chat and embeddings. CQR does keep the thin `cqrs-model-gateway` from HLD §10.16, because that process is the only one allowed to hold the Neev credential (DD-11). |
| A CQR IAM gateway | Istio, Workload Identity, and the bank IAM. |
| A log-ingestion platform, or a BigQuery client on the request path | Drishti holds MB and NB logs. CQR calls the Drishti Safe API. `cqrs-projections` is the only CQR identity with BigQuery, and it reads summary tables only (HLD §10.15, DD-03). |
| A separate “semantic search” service beside knowledge | pgvector is a query inside `cqrs-knowledge` (DD-08). |
| A separate network service for the RCA gate | The gate is mandatory. It is code inside `cqrs-decision`, with the C1–C7 and F1–F7 tests from HLD §12. |
| Jira as the ticket system | CRM is the phase-1 system of engagement. ServiceNow is the ITSM side, same connector (DD-09, DD-10). |
| Core-banking writes | HLD §2.3 and the blueprint action registry. CQR proposes. It does not re-initiate a payment. |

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

The agent has **no database credentials**, **no Drishti credentials**, and **no Neev credentials**. It can only call MCP tools. MCP checks the tool against the case and then calls the owning service. Neev is called by `cqrs-model-gateway` only. That keeps the meeting’s MCP constraint and DD-11 together.

---

## 3. Diagram — entire flow, every workload

Every phase-1 workload is on this diagram, plus `cqrs-notify` for release 2. The agent’s only outbound arrow is to `cqrs-mcp`. Neev is reached only from `cqrs-model-gateway`.

```mermaid
flowchart TB
  subgraph CALLERS["Callers"]
    CRM["CRM release 1"]
    UI["Custom UI release 2"]
    SDK["CQR Assistant SDK release 2"]
    AOS["AI Banking orchestrator release 2"]
  end

  subgraph EDGE["CQR front of the chain"]
    API["cqrs-api"]
    ORCH["cqrs-orchestrator"]
    AG["cqrs-agent"]
    MCP["cqrs-mcp"]
  end

  subgraph TOOLS["MCP tool services"]
    INT["cqrs-intent"]
    CTX["cqrs-context"]
    KN["cqrs-knowledge"]
    EV["cqrs-evidence"]
    HL["cqrs-health"]
    DEC["cqrs-decision"]
    GD["cqrs-guidance"]
    MGW["cqrs-model-gateway"]
    TK["cqrs-tickets"]
  end

  subgraph OFF["Off the request deadline"]
    LEARN["cqrs-learning"]
    PROJ["cqrs-projections"]
    IDX["cqrs-indexer"]
    ADMIN["cqrs-admin"]
    NTF["cqrs-notify release 2"]
  end

  subgraph DATA["CQR state"]
    PG[("Cloud SQL Postgres and pgvector")]
    RD[("Memorystore Redis")]
    PS["Pub/Sub"]
    BQ[("BigQuery summary tables")]
  end

  subgraph PLAT["Platforms CQR calls"]
    NEEV["Neev governance API"]
    DRI["Drishti Safe API"]
    CORE["Status, rules, and Finacle reads"]
    SNOW["ServiceNow"]
    NOTE["Bank notification API"]
  end

  CRM -->|"REST"| API
  UI -->|"REST"| API
  SDK -->|"REST"| API
  AOS ==>|"A2A mTLS"| ORCH
  API -->|"gRPC"| ORCH
  ORCH -->|"gRPC"| AG
  ORCH --> PG
  AG -->|"MCP"| MCP

  MCP --> INT
  MCP --> CTX
  MCP --> KN
  MCP --> EV
  MCP --> HL
  MCP --> DEC
  MCP --> GD
  MCP --> MGW
  MCP --> TK

  INT --> MGW
  INT --> RD
  GD --> MGW
  IDX --> MGW
  MGW --> NEEV

  CTX --> CORE
  DEC --> CORE
  DEC --> PG
  KN --> PG
  EV --> DRI
  HL --> RD
  GD --> PG
  TK --> PG
  TK -.-> PS
  TK -.-> CRM
  TK -.-> SNOW

  PS -.-> LEARN
  PS -.-> TK
  PS -.-> NTF
  LEARN --> PG
  PROJ --> BQ
  PROJ --> PG
  PROJ --> RD
  IDX --> PG
  ADMIN --> PG
  ADMIN --> RD
  NTF -.-> NOTE
```

Solid arrows are synchronous. Dotted arrows are async. The thick arrow is A2A and exists only in release 2.

| On the diagram | How it sits in the flow |
|---|---|
| `cqrs-api`, `cqrs-orchestrator`, `cqrs-agent`, `cqrs-mcp` | Every request. The agent calls nothing except MCP. |
| `cqrs-intent`, `cqrs-context`, `cqrs-knowledge`, `cqrs-health`, `cqrs-decision`, `cqrs-guidance` | First parallel wave, then decide, then render. |
| `cqrs-evidence` | Only after `cqrs-decision` returns `run=true`. FPN selects Mobile Banking or Net Banking. |
| `cqrs-model-gateway` | Only Neev caller. Intent, guidance, and the indexer reach it. The agent does not. |
| `cqrs-tickets` | Outbox on the request. CRM and ServiceNow delivery is async. |
| `cqrs-learning`, `cqrs-projections`, `cqrs-indexer`, `cqrs-admin` | Not on the CRM deadline. |
| `cqrs-notify` | Release 2. Push and SMS. Dark in the CRM release. |

`cqrs-decision` contains the RCA gate and the rules adapter. They are not extra services. CQR does not call the FD, RD, deposits, fund transfer, statement, home loan, or credit card agents. An origination intent returns `OUT_OF_SCOPE` to the AI Banking orchestrator.

---

## 4. Service catalogue

Every row is a Go deployable unless noted. “Scale” is what drives HPA, not a promise of replica count. The product use cases and the developer contract for each row are in `CQRS-Service-Guide.md`. Do not brief from this table alone.

### 4.1 Edge and control of the workflow

| Service | Does | Does not | Listens | Calls | State | Scale on | If it fails |
|---|---|---|---|---|---|---|---|
| `cqrs-api` | CRM now, custom UI and the SDK later. Authn, masking, rate limit, FPN required (`MBR` or `NB`), idempotency key | Device risk, bot scoring, routing to FD or loans | REST `/v1/cqrs/q/**` and `/v1/cqrs/c/**` | Orchestrator gRPC | Stateless | Request rate, p90 | 503. No partial ticket. Auth down rejects; it does not bypass |
| `cqrs-orchestrator` | Intake plus workflow. Persist the masked request, dedup, F7 short-circuit, deadline, parallel plan, circuit breakers | Free-text generation, Drishti, Neev | gRPC, and A2A in phase 2 | Agent gRPC, Postgres for the case row | Case and step state in Postgres | In-flight cases, p90 | Safe text from the last committed step, or a held case |
| `cqrs-admin` | Templates, catalogue, kill switch, tool allow-list | Customer traffic | Internal HTTPS, SSO | Postgres, Redis | Config | None. Min 2 | Last published config remains |

### 4.2 Agent and MCP

| Service | Does | Does not | Listens | Calls | State | Scale on | If it fails |
|---|---|---|---|---|---|---|---|
| `cqrs-agent` | One resolution episode. Chooses tools from the fixed catalogue. Stops at the iteration cap | Direct SQL, direct Drishti, direct Neev, direct CRM, calling other bank agents | gRPC from orchestrator | MCP only | Stateless. Episode is the orchestrator’s row | In-flight episodes | Orchestrator returns the template for the category and does not invent a cause |
| `cqrs-mcp` | MCP server. Tool list, JSON schema, authz, timeout, audit of every tool call. `get_safe_rca` is the one log tool for both channels | Business rules, embeddings, ticket policy, Neev credentials | MCP Streamable HTTP, mTLS, mesh only | gRPC to tool owners | Stateless | Tool-call rate | Agent receives a tool error and finishes from the tools that succeeded |

Iteration cap, from HLD §10.5 and E2E §13.3: **3 iterations**. Tools inside one iteration run in parallel and count as one iteration. **One** `neev.chat`. **One** `get_safe_rca`. No tool may call the agent. The first draft’s cap of 8 tool calls is withdrawn.

### 4.3 Tools the MCP server is allowed to call

| Service | MCP tool | Does | Calls | Hot path |
|---|---|---|---|---|
| `cqrs-intent` | `classify_issue` | Catalogue, then rules, then fingerprint, then in-process classifier. Neev only on a miss, and only via the model gateway | gRPC to `cqrs-model-gateway`, Redis cache | Yes |
| `cqrs-context` | `get_context` | Facts for this FPN and this customer reference. Ownership check. Payment status for DD-17 | Existing status and profile APIs | Yes |
| `cqrs-knowledge` | `search_known_pattern` | HNSW search over sanitised patterns and runbook chunks | Postgres pgvector | Yes |
| `cqrs-evidence` | `get_safe_rca` | One method. FPN selects Mobile Banking or Net Banking. Returns the Safe RCA Object, never a raw log page | Drishti Safe API | Only when the gate returns `run=true` |
| `cqrs-health` | `get_service_health` | Read the Redis snapshot of `service_health_summary` and `partner_bank_status` | Redis, filled by projections | Yes, Redis only |
| `cqrs-decision` | `decide` | Rules adapter, then C1–C7 / F1–F7, then DD-09 and DD-17. No model | Rules snapshot and the tool results passed in | Yes |
| `cqrs-guidance` | `render_guidance` | Approved template. Locale fallback. Forbidden-term check. Audience `STAFF` or `CUSTOMER` | Postgres templates. Paraphrase only via the model gateway, flag off by default | Yes |
| `cqrs-model-gateway` | `neev.chat`, `neev.embed` | The only Neev caller. Caps, exact cache, daily shed, stub in load and shadow | Neev governance HTTPS | Chat: miss path only. Embed: never on the request |
| `cqrs-tickets` | `propose_ticket` | Dedup, HITL queue when confidence or impact requires it, outbox to CRM and ServiceNow | Postgres, then CRM and ServiceNow REST | Propose is short. Delivery is async |
| `cqrs-learning` | none on the request | Feedback, fingerprint stats, pattern promotion after HITL | Pub/Sub, Postgres | **No** |
| `cqrs-projections` | none on the request | Refresh summary read models from BigQuery summary tables and from events | BigQuery job, Postgres, Redis | **No.** Scheduled |
| `cqrs-indexer` | none on the request | Embed changed chunks. Skip unchanged hashes | gRPC to the model gateway, Postgres | **No.** CronJob |
| `cqrs-notify` | none in the CRM release | Phase 2 push and SMS, collapsed per incident | Bank notification API | Phase 2 |

`classify_issue` returning “home loan origination” or “open FD” does **not** cause CQR to call those agents. The orchestrator returns `OUT_OF_SCOPE` so AI Banking’s orchestrator can route the product journey. CQR’s scope is a failed or unclear servicing journey and the ticket that follows.

### 4.4 Why these are split, and why the others are not

Independent scale and independent failure are the only reasons to pay for another service.

| Split | Reason |
|---|---|
| API vs orchestrator | CRM and the custom UI need a stable REST contract. The workflow engine scales on in-flight cases and must not parse HTTP edge concerns. |
| Orchestrator vs agent | The agent is the only process with a model conversation. It can be capped, killed, and audited without stopping case persistence. |
| Agent vs MCP | The meeting constraint. The model process cannot hold DB or core credentials. |
| MCP vs each tool | A tool team can ship `cqrs-evidence` without redeploying the agent. MCP’s allow-list is the choke point. |
| Intent vs decision | Decision must stay deterministic. The model call sits in the gateway, not in the gate. |
| Model gateway vs intent and guidance | DD-11. One credential, one token ledger, one place that sheds to templates. |
| Evidence vs knowledge | Drishti credentials stay in one service. A Drishti incident must not take down known-pattern lookup. |
| Tickets vs the hot path | CRM rate limits and the HITL queue must not hold orchestrator threads (DD-14). |
| Learning and projections as their own workloads | Different identity. Projections are the only BigQuery principal. Learning is a consumer. Neither belongs in the request deadline. |
| Indexer as a job | Embedding is bursty. A Deployment would sit billed at idle. |
| Notify in phase 2 | The CRM release answers inside the CRM session. |

| Kept inside an existing service | Not a further deployment | Why |
|---|---|---|
| RCA gate C1–C7 / F1–F7 | `cqrs-decision` | The conditions are mandatory. A 20 ms function does not justify a hop. |
| Rules adapter | `cqrs-decision` | It calls the existing MB/NB rules service. |
| Intake, dedup, F7 | `cqrs-orchestrator` | Same case row, same transaction. |
| Semantic search | `cqrs-knowledge` | pgvector query, DD-08. |
| Sanitiser | Drishti `drishti-safe-api` | DD-02. Fail closed. CQR never receives the raw object. |
| Log ingestion | Drishti and the bank pipeline | CQR does not collect logs. |
| IAM | Mesh and Workload Identity | No CQR security gateway. |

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
| `get_safe_rca` | correlation id, fpn, the gate’s `run` reasons | Safe RCA Object: category, safe message, retry flag, ticket flag. No pod, namespace, stack, or SQL | Gate did not return `run=true`. FPN disagrees with the case. Sanitiser returns `SANITIZE_FAILED` (caller then uses the generic template) |
| `decide` | Intent, context, pattern, health | `GUIDANCE`, `TICKET`, `ESCALATE`, `NO_ACTION`, `OUT_OF_SCOPE`, plus `rca.run` and the C/F reason codes. `should_retry` | On a payment module, `should_retry=true` unless status is `NOT_DEBITED`. `SUCCESS`, `REVERSED`, `PENDING`, `UNKNOWN`, and a status-API failure force `should_retry=false` (DD-17) |
| `render_guidance` | Decision, template id, audience, locale | Frozen sentence, template id, template version | Forbidden term in the output. Audience `CUSTOMER` with a template that is not approved for customers. A second render of a case that already has a frozen sentence |
| `propose_ticket` | Decision, idempotency key | `proposed`, `deduped`, or `queued_for_hitl` | Functional outcome (DD-09). Low confidence or high impact goes to the HITL queue instead of auto-create (DD-13). Payload contains a correlation id and the safe summary only (DD-10) |
| `neev.chat` | Operation, prompt version, variables | Structured JSON, token counts. Prompt and completion are not stored | Any caller other than intent or guidance, via the model gateway. Second chat in the same case. Daily ceiling exhausted (`BUDGET_EXHAUSTED`, then the template) |

`get_safe_rca` is the single log interface from the meeting. `fpn=MBR` selects Mobile Banking. `fpn=NB` selects Net Banking. The bytes are read inside Drishti. CQR receives the Safe RCA Object from HLD §14.1.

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
  opt Gate returns run equals true
    AG->>MCP: get_safe_rca for this FPN
    MCP-->>AG: Safe RCA Object or SANITIZE_FAILED
    AG->>MCP: decide once more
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

`get_safe_rca` is not in the first parallel wave. It runs only when `decide` evaluates C1–C7 and is not suppressed by F1–F7 (HLD §12). A functional error, a known fingerprint, an isolated failure, or a cached result does not call Drishti. F7 is also applied earlier: the orchestrator returns the frozen sentence on a duplicate and does not start an episode.

## 7. Phase 2 sequence — customer

The same orchestrator, agent, and MCP. Two new doors:

- Custom UI uses `cqrs-api` with a customer session token issued by the channel, audience `CUSTOMER`.
- AI Banking’s orchestrator opens the case with A2A. It does not call MCP itself. CQR’s agent remains the only MCP client.

Customer sentences come from customer-approved templates. Staff sentences are not reused on that audience. Notify runs only after a ticket status change, and SMS is off unless compliance has switched it on.

---

## 8. Data

| Store | Who may connect | Contents |
|---|---|---|
| Cloud SQL `cqr` | orchestrator (cases), knowledge, decision (rule snapshot read), guidance (templates), tickets (outbox, HITL), learning, projections, admin, indexer | Cases, frozen sentence, templates, catalogue, patterns, embeddings, outbox, summaries. Schema is the LLD §6 DDL |
| Redis | intent cache, health, model-gateway token ceiling, idempotency | No system of record. Key shapes are LLD §6.3 |
| Drishti Safe API | `cqrs-evidence` only | Sanitised object. Raw MB and NB logs stay in Drishti |
| BigQuery summary tables | `cqrs-projections` only | Pre-aggregated tables named in HLD §13. `maximum_bytes_billed` on every job. No raw log dataset |
| Neev | `cqrs-model-gateway` only | Chat and embeddings. Prompts are not stored (DD-15) |
| CRM / ServiceNow | `cqrs-tickets` only | Cases and incidents |

One Cloud SQL instance, HA, private IP, pgvector. The agent, MCP, and model-gateway service accounts have **no** `cloudsql.client` role. The projections service account is the only BigQuery job user, and it has no `cloudsql.client` on the primary beyond the summary tables it writes.

Frozen sentence (DD-18): `customer_message`, template id, and version are insert-only. Template rollback and a later paraphrase do not rewrite it. “Raise a complaint” starts the grievance clock. Dedup does not reset that clock.

FPN is stored on the case. A case opened with `MBR` does not read NB logs, and the reverse. The evidence service enforces that. MCP passes the case FPN and ignores a conflicting value in the tool arguments.

---

## 9. Communication standard

| Path | Protocol | Auth |
|---|---|---|
| CRM or custom UI → `cqrs-api` | HTTPS JSON, `/v1/cqrs/q/**` and `/v1/cqrs/c/**` | OAuth 2.0 client (CRM) or channel token (customer release) |
| AI Banking orchestrator → `cqrs-orchestrator` | A2A, mTLS | Orchestrator principal only. Customer release |
| api → orchestrator, orchestrator → agent, MCP → tools, intent/guidance/indexer → model gateway | gRPC, mTLS, Istio | Workload Identity per service. AuthorizationPolicy names the caller |
| agent → MCP | MCP Streamable HTTP, mTLS | Agent principal only |
| model gateway → Neev | HTTPS to the governance host | Chat quota and embed quota are separate. Load and shadow mount the stub, not the production key |
| evidence → Drishti Safe API | Existing contract in HLD §14.1, mTLS | Evidence principal only |
| tickets → CRM, ServiceNow | HTTPS, OAuth client credentials | Idempotency key, max 5 retries, dead letter |
| projections → BigQuery | BigQuery jobs API | Summary datasets only |
| Domain events | Pub/Sub topics in LLD §7 | Ticket delivery, feedback, learning. Not logs |

Budgets are the HLD §17.2 P95 numbers. The 1.2 s total in the first draft of this note is withdrawn.

| Hop | Budget |
|---|---|
| Edge + `cqrs-api` | 60 ms |
| Intake + intent | 150 ms |
| Resolution, rules, knowledge | 300 ms |
| RCA gate inside `decide` | 20 ms |
| Safe RCA, sync | 2.5 s, otherwise `202` and the async path |
| Explain, template / paraphrase | 50 ms / 1.2 s |
| Ticket reference | async; provisional reference ≤ 200 ms |
| **Total** | functional ≤ 1.5 s; known technical ≤ 2.5 s; with RCA ≤ 6 s; with ticket ≤ 8 s |

The copied deck’s “40–60% faster” line is not a measured baseline. HLD §12.4’s 80–95% RCA-cost reduction is the design intent of the gate, and it is confirmed only after phase 0 measures how often C1–C7 actually fire.

---

## 10. Cost controls

No monthly rupee estimate is in this HLD. A number without a measured CQR request rate and the NEEV price card would be fiction. The controls are:

| Driver | Control |
|---|---|
| Neev chat | Ladder in DD-15: catalogue, rules, fingerprint, in-process classifier, exact cache, then one chat. Caps 256/32 for classify. Daily shed returns `BUDGET_EXHAUSTED` and the template. Prompt text is not logged |
| Neev embed | Indexer, through the model gateway, content hash, batch. Never on the request |
| Drishti / logs | Gate C1–C7 / F1–F7. Safe object only. One tool, FPN selects the channel. Request path has no BigQuery role |
| BigQuery | `cqrs-projections` only, summary tables, partition prune, `maximum_bytes_billed` (HLD §20.7) |
| Data Access audit | Workload `DATA_READ` off. Admin Activity on. Narrow break-glass sink only (DD-16) |
| Postgres | Cases, templates, vectors, summaries. No log table. pgvector in this instance (DD-08) |
| GKE | Autopilot. HPA on the hot services. Indexer and projections are jobs. Notify is not deployed for the CRM release |
| CRM | Dedup, HITL, outbox. A spike cannot open one ticket per retry |
| Volume point | HLD §17.1 and §20.2: 2 crore logins/day, design assumption 2–5% become a CQR request, size for 10 lakh resolutions/day and 500 requests/s on the resolution chain. Phase 0 confirms the band |

The rupee tables in HLD §20 stay the control list. This note does not add a new monthly total. Phase 0 still has to count requests/day, payment fraction, gate-open fraction, bytes per gated job, and tokens by operation.

---

## 11. Security

| Rule | Implementation |
|---|---|
| Customer id in the utterance is not an identity | `cqrs-api` takes the customer reference from the CRM payload’s authenticated customer, or from the channel token. Tool arguments cannot override it |
| Transaction id is not proof of ownership | `get_context` checks the pair. Mismatch is a tool error, not an empty RCA |
| Agent cannot widen a query | MCP drops `get_safe_rca` unless the gate returned `run=true`, and it forces FPN to the case |
| Staff vs customer text | `audience` is set by the door (CRM = `STAFF`, custom UI and A2A customer session = `CUSTOMER`). The agent cannot switch it. Forbidden terms from HLD Appendix B are rejected in both |
| Secrets | Secret Manager CSI. The Neev secret is mounted on `cqrs-model-gateway` only |
| Audit | Every MCP tool call: case id, tool, latency, token count, allow or deny. No prompt body. Decision trace carries correlation id (P10) |
| Data access logs | Workload `DATA_READ` off (DD-16). Admin Activity on |
| What crosses from Drishti | The keep-list in HLD §10.8. Anything else is `SANITIZE_FAILED` and the generic template |

---

## 12. Delivery plan for the review

Two phase vocabularies are in use. They are different axes.

| Axis | Source | Meaning |
|---|---|---|
| Audience | 28 October meeting | Release 1: CRM staff. Release 2: custom UI, CQR Assistant SDK, and A2A from AI Banking. |
| Capability | HLD §24 | 0 foundation, 1 functional and known technical, 2 sanitised RCA and ticketing, 3 learning and scale. |

Release 1 can ship capability 0 and 1, and capability 2 once the Drishti and CRM contracts are signed. Release 2 is a new door onto the same services, plus `cqrs-notify` and the SDK. It is not a new resolution engine.

| Slice | HLD capability | Demo | Services |
|---|---|---|---|
| A | 0 | CRM POST returns a catalogue sentence. FPN stored. No model, no Drishti | api, orchestrator, agent, mcp, intent, decision, guidance |
| B | 0 | Pending, reversed, success, and status-down UPI never set `should_retry` | context |
| C | 1 | Fingerprint hit changes the template. Duplicate returns the frozen sentence | knowledge, indexer, model gateway stub |
| D | 1 | Redis health snapshot changes the decision. Banner on a system-wide outage | health, projections |
| E | 2 | Gate open, one Safe RCA tool, MB and NB by FPN, fail closed | evidence |
| F | 2 | Deduped CRM and ServiceNow reference, or HITL queue | tickets |
| G | 3 | Feedback promotes a pattern only after approval | learning |
| H | Release 2 | Custom UI, SDK, A2A, customer templates. Notify stays dark until compliance switches it on | notify, SDK |

Internal review walks A–C against the HLD message catalogue. Prasad review uses this map plus a walkthrough of A and B. Aditi and Shahanas own CRM and AI Banking feasibility. Indra’s microservice model is this catalogue.

---

## 13. Decisions for the room

| # | Decision |
|---|---|
| 1 | `CQRS-HLD.md` and `CQRS-LLD.md` remain the product and contract documents. This file is the deploy map onto the 28 October chain. |
| 2 | Seventeen phase-1 workloads, one MCP server, one agent. Eighteen when `cqrs-notify` is switched on. The SDK is a client. |
| 3 | The agent calls MCP and nothing else. MCP calls tools over gRPC. Neev is called only by `cqrs-model-gateway`. |
| 4 | Mobile Banking and Net Banking evidence is `get_safe_rca` with the case FPN. The sanitiser stays in Drishti. |
| 5 | Product agents are out of scope. An origination intent returns `OUT_OF_SCOPE`. CQR does not write to core banking. |
| 6 | The HLD P95 table is the latency contract. A new rupee total is not added on top of HLD §20. |

Open items before slice E: the Drishti Safe API contract already drafted in HLD §14.1 needs a signature, the CRM idempotency contract, and the A2A identity AI Banking will present.
