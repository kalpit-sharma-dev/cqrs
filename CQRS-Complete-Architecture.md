# CQRS architecture

Customer Query Resolution (CQR) answers a logged-in Mobile Banking or Net Banking servicing question and, when the question cannot be answered safely, raises a complaint. The same chain serves a general question and a payment failure. Ask Now is the general-query use of that chain: an agentic RAG over approved knowledge. It is not a second platform and it does not move money.

Phase 1 deploys 17 workloads: 15 services plus `cqrs-projections` and `cqrs-indexer`. Phase 2 adds `cqrs-notify`. The count comes from `CQRS-MCP-Microservice-Architecture.md`.

## Scale this diagram is built for

5 crore customers and 2 crore Mobile Banking and Net Banking logins a day. A login is not a call to this system. The design point is 10 lakh help requests a day, about 500 requests a second on the resolution chain, with autoscale to 1,000 and then a shed to the template. A cached banner can answer 100,000 requests a second without the agent, Neev, or a payment-status read. The arithmetic and the control mapping are in `CQRS-Scale-Security-Validation.md`. HLD v1.4 is the binding statement.

## Diagram

![CQRS architecture](CQRS-Complete-Architecture.svg)

## Mermaid

Solid arrows are synchronous. Dotted arrows are async. The thick arrow is A2A and exists only in release 2. `cqrs-mcp` calls `cqrs-evidence` only after `decide` returns `run=true`. That gate is code inside `cqrs-decision`, not a hop of its own.

```mermaid
flowchart TB
  subgraph CALLERS["Callers"]
    CRM["CRM staff, release 1"]
    UI["Custom UI, release 2"]
    ASK["MB and NB assistant<br/>Ask Now general query, release 2"]
    AOS["AI Banking orchestrator, release 2"]
  end

  subgraph EDGE["Front of the chain"]
    API["cqrs-api"]
    ORCH["cqrs-orchestrator"]
    AG["cqrs-agent"]
    MCP["cqrs-mcp"]
  end

  subgraph TOOLS["MCP tool services"]
    INT["cqrs-intent<br/>classify_issue"]
    CTX["cqrs-context<br/>get_context"]
    KN["cqrs-knowledge<br/>search_known_pattern"]
    EV["cqrs-evidence<br/>get_safe_rca"]
    HL["cqrs-health<br/>get_service_health"]
    DEC["cqrs-decision<br/>decide"]
    GD["cqrs-guidance<br/>render_guidance"]
    MGW["cqrs-model-gateway<br/>neev.chat and neev.embed"]
    TK["cqrs-tickets<br/>propose_ticket"]
  end

  subgraph OFF["Off the request deadline"]
    LEARN["cqrs-learning"]
    PROJ["cqrs-projections"]
    IDX["cqrs-indexer"]
    ADMIN["cqrs-admin"]
    NTF["cqrs-notify, release 2"]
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

  subgraph OUT["What the caller receives"]
    SENT["Frozen sentence, deep link, or case id"]
    SCOPE["OUT_OF_SCOPE for origination"]
  end

  CRM -->|"REST"| API
  UI -->|"REST"| API
  ASK -->|"REST"| API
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
  GD --> SENT
  TK --> PG
  TK -.-> PS
  TK -.-> CRM
  TK -.-> SNOW

  ORCH --> SCOPE
  SCOPE --> AOS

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

## How a request moves

CRM, the custom UI, and the Mobile and Net Banking assistant call `cqrs-api` over HTTPS. The assistant is where Ask Now appears: a logged-in customer asks a general question. AI Banking does not call the API. In release 2 it calls `cqrs-orchestrator` over one A2A relationship.

`cqrs-api` checks the session, requires the product header `MBR` or `NB`, masks the utterance, and enforces the kill switch. Auth down rejects the call. The kill switch returns the complaint link and writes no ticket.

`cqrs-orchestrator` stores the masked case, drops a duplicate, and returns the frozen sentence on a repeat. It stops the loop at three iterations. Tools inside one iteration run in parallel and count as one. One `neev.chat`. One `get_safe_rca`.

`cqrs-agent` chooses the next tool. It has no database, no Drishti credential, and no Neev credential. `cqrs-mcp` is the only door. A tool never calls the agent.

## Two uses of the same tools

| Question | Tools | Result |
|---|---|---|
| General query, Ask Now | `classify_issue`, `search_known_pattern`, `get_context`, `render_guidance` | A cited passage and a deep link. Neev paraphrases an approved template only when that flag is on. |
| Functional rule, such as a limit, KYC, or cooling period | `classify_issue`, `get_context`, `decide`, `render_guidance` | The rule explanation. No ticket. |
| Payment or technical fault | Those, plus `get_service_health`. `get_safe_rca` only when `decide` sets `run=true` | Status is read before advice. A pending, reversed, unknown, or failed status read says do not pay again. |
| Origination: FD, RD, deposit, statement, home loan, card | `classify_issue` returns out of scope | `OUT_OF_SCOPE` goes back to AI Banking. CQR does not call those apps. |
| No safe span, or the customer asks to complain | `propose_ticket` | CRM case id. ServiceNow only for ITSM. Delivery is the outbox. Low confidence waits for a person. |

`cqrs-decision` holds the rules adapter and the RCA gate, conditions C1–C7 and suppressors F1–F7. It does not call a model. `cqrs-model-gateway` is the only process with a Neev credential. Intent, guidance, and the indexer reach Neev through it. The agent does not.

## Off the deadline

| Workload | Role |
|---|---|
| `cqrs-learning` | Thumbs-down and fingerprint stats. A pattern is promoted only after a person approves it. |
| `cqrs-projections` | The only BigQuery identity. Summary tables, partition prune, `maximum_bytes_billed`. Never raw logs. Fills the health snapshot in Redis. |
| `cqrs-indexer` | Batch-embeds changed chunks through the model gateway. Skips an unchanged content hash. |
| `cqrs-admin` | Catalogue, templates, flags, kill switch, banner, HITL, tool allow-list. Last published config remains if admin is down. |
| `cqrs-notify` | Release 2. Push and SMS through the bank notification API, collapsed per incident. Dark in the CRM release. |

## State and platforms

| Store or platform | Who uses it | What stays out |
|---|---|---|
| Cloud SQL Postgres and pgvector | Cases, templates, tickets, sanitised chunks | Raw logs, stack traces, full card numbers |
| Memorystore Redis | Dedup, limits, Neev cache, health snapshot | Cross-customer payloads |
| Pub/Sub | Ticket outbox, learning, notify | The customer wait |
| BigQuery summary tables | `cqrs-projections` only | Raw log scans |
| Neev | `cqrs-model-gateway` only | A second model platform |
| Drishti Safe API | `cqrs-evidence` only, after the gate | Pod names, SQL, stack traces |
| Status, rules, Finacle reads | `cqrs-context` and `cqrs-decision` | Any payment command |
| CRM and ServiceNow | `cqrs-tickets`, async | Internal troubleshooting text |
| Bank notification API | `cqrs-notify`, release 2 | A message on every case |

## What this diagram leaves out on purpose

The concept note asks for self-healing writes, a live Jira connection, and speech. The HLD and the service catalogue already decided those:

- CQR does not retry a payment, change a limit, edit a profile, or manage a card. Guidance returns a deep link. The product app performs the action.
- Release notes enter `cqrs-knowledge` after a person approves the chunk. The agent does not open Jira.
- Locale lives in approved templates. Speech stays in the channel.
- Device risk and bot scoring stay on the bank edge. CQR does not build a second gateway, a second Neev, or a log collector.
- Non-logged-in troubleshooting is later scope. The logged-in journey is the priority in the concept note.

## Sources

`1000431061.pdf` (concept note), `CQRS-HLD.md` §10 and §11, `CQRS-LLD.md`, `CQRS-MCP-Microservice-Architecture.md` §1–§5, `CQRS-Service-Guide.md` U1–U18, `CQRS-E2E-Architecture.md`, `CQRS-Agent-Service-Topology.md`, `CQRS-Resolution-Flow.md`.
