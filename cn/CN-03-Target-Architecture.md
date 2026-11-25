# Target architecture

One resolution engine. Four adapters. The engine is the seventeen Go workloads already named on this branch, with Aerospike in the place Memorystore occupied, and with the prototype's registry, learning plane, and action contract added inside those workloads. `cqrs-notify` remains the later worker for a message that must leave the session.

## 1. Callers

| Caller | Adapter | Session | What it is allowed to ask |
|---|---|---|---|
| Mobile Banking | React Native assist module, behind the bank edge | Channel session. Logged-in first. Pre-login only for `login` and `security` | A failure event, a decline, a repeated MPIN, a blocked-screen signal, or an explicit Ask. |
| Internet Banking | Web panel, same contract as the module | Channel session, logged-in | The same, for modules that exist on the web. |
| AI Banking | A2A into `cqrs-orchestrator` from the existing bank orchestrator | The orchestrator's delegated identity, plus the customer's channel token | A servicing failure or a "not ours" classification. Origination (open FD, home loan, card origination) returns `OUT_OF_SCOPE` and the bank orchestrator continues. |
| CRM staff | REST, staff audience | Staff IdP, then a case entitlement | The same engine. The sentence is the staff template. The frozen customer sentence, once it exists, is what the contact centre reads back. |
| Ops console | REST to `cqrs-admin` only | Staff IdP. Operator, approver, auditor | Registry, rules, clusters, use cases, JIRA proposals, pause, kill switch, banner. No customer resolution. |

The log selector on every case is `MBR` or `NB`. AI Banking does not introduce a third log estate (CN-D12). A customer id in the body is ignored. The customer reference comes from the token.

A login, a splash, a balance read, a card authorisation, and a payment submit do not call the resolution chain. Payment submit does not wait on the assistant. The prototype's proactive behaviour is tied to a failure, a decline, a repeated MPIN, a risky-app block, or the next login after a decline that was saved for that customer. It is not tied to a successful login.

## 2. Closed set of outcomes

Every caller receives one of these. The chips, when present, are route ids the channel already owns.

| Outcome | When | Ticket |
|---|---|---|
| `RULE` | A business rule explains the failure. Journey 2. | No |
| `KNOWN` | An approved pattern or an approved defect explains it. Journey 3. | No new ticket. An existing defect key may be linked on the internal trace. |
| `DO_NOT_RETRY` | Payment status is success, pending, unknown, reversed, or the status read failed. Journey 6's first query. | No, unless the customer asks, or a watch they accepted later opens a dispute. |
| `NOT_OURS` | The subject is another bank, a third-party app, or an external scheme party. Journey 6's second query, and the biller cluster. | No MB/NB ticket. An alert may go to the owning operations queue. |
| `GUIDED_ACTION` | The sentence plus one or more allow-listed routes. Journeys 1, 4, 5, 7. | Only when the action is a fraud report or a complaint the customer accepted. |
| `TICKET` | The session cannot resolve it, the customer asked to complain, or the gate says the technical case is unknown or severe. | Yes. Sanitised RCA is attached asynchronously (CN-D09). |
| `OUT_OF_SCOPE` | Origination, or a module that is switched off. | No |
| `BANNER` | A published outage or the kill switch. | No new per-customer incident. |
| `DEGRADED` | A dependency failed closed. | No, unless policy for that category already required one. |

The customer sees the frozen sentence for that outcome. The staff trace may also carry the trail types from the prototype: `SIGNAL`, `CONTEXT`, `CLASSIFY`, `DIAGNOSE`, `PREDICT`, `ACT`, `RESOLVE`, `RISK`.

## 3. Planes

```text
Channel event or Ask or CRM or A2A
        |
        v
   cqrs-api            authn, mask, rate limit, correlation id, paste scan
        |
        v
   cqrs-orchestrator   case, dedup, deadline, module switch, cohort, outbox
        |
        v
   cqrs-agent          at most three iterations, tools only
        |
        v
   cqrs-mcp            fixed catalogue, mTLS
        |
        +---- classify_issue, get_context, search_known_pattern,
        |     get_service_health, decide, render_guidance,
        |     propose_action, propose_ticket
        |
        +---- get_safe_rca     only if the gate returns run
        +---- neev.chat        only on a classifier miss, via the model gateway

Command plane, off the customer's wait where the work is slow
        propose_ticket, fraud report, statement-email command,
        schedule watch, schedule "notify when fixed"

Learning plane, never on the request deadline
        error clusters, use-case drafts, JIRA poll,
        embeddings, projections, RCA attach on the ticket
```

## 4. Runtime picture

```mermaid
flowchart TB
  subgraph CH["Adapters"]
    RN["Mobile Banking<br/>React Native module"]
    WEB["Internet Banking<br/>web panel"]
    AIB["AI Banking<br/>existing orchestrator"]
    CRM["CRM staff"]
    OPS["Ops console<br/>staff web"]
  end

  subgraph EDGE["Bank edge, already exists"]
    EG["Gateway, WAF, device risk, channel session"]
  end

  subgraph CQ["CQR on GKE, Go"]
    API["cqrs-api"]
    ORCH["cqrs-orchestrator"]
    AG["cqrs-agent"]
    MCP["cqrs-mcp"]
    TOOLS["intent, context, knowledge,<br/>health, decision, guidance,<br/>model gateway, tickets"]
    ADMIN["cqrs-admin"]
    LEARN["learning, projections, indexer"]
  end

  subgraph DATA["State"]
    PG[("Cloud SQL PostgreSQL<br/>and pgvector")]
    AS[("Aerospike")]
    PS["Pub/Sub"]
  end

  subgraph EXT["Platforms CQR calls"]
    NEEV["Neev chat and embeddings"]
    DRI["Drishti Safe API"]
    BANK["Profile, status, rules,<br/>name enquiry, device-risk flags"]
    TIX["CRM and ServiceNow"]
    JIRA["JIRA, learning plane only"]
  end

  RN --> EG
  WEB --> EG
  EG --> API
  AIB ==> ORCH
  CRM --> API
  OPS --> ADMIN
  API --> ORCH
  ORCH --> AG
  AG --> MCP
  MCP --> TOOLS
  ORCH --> PG
  ORCH --> AS
  TOOLS --> AS
  TOOLS --> PG
  TOOLS --> NEEV
  TOOLS --> DRI
  TOOLS --> BANK
  TOOLS --> PS
  PS --> TIX
  LEARN --> JIRA
  LEARN --> PG
  ADMIN --> PG
  ADMIN --> AS
```

A2A is the thick arrow. Everything the customer waits on is a solid request. JIRA, projections, embeddings, and the RCA attachment are off that wait.

## 5. What each capability does to the runtime

| # | Capability | Runtime consequence |
|---|---|---|
| 1 | All modules | Twelve rows in the module registry. The classifier can name any of them. A row that is off returns `OUT_OF_SCOPE` with the channel's phone-banking route. |
| 2 | Ours or not ours | `classify_issue` can return `NOT_OURS` with an owner hint (`UPI_OPS`, `BBPS`, `OTHER_BANK`, `THIRD_PARTY`). `decide` then forbids an MB/NB ServiceNow create. |
| 3 | Proactive | The channel emits a typed event. The orchestrator suppresses a second nudge in the same session. The sheet opens only when a published use case matches. |
| 4 | Deep link | `propose_action` returns route ids. The model cannot return a URL. |
| 5 | Plug and play | Publish, pause, and the 10-to-100 cohort are data. A channel adapter is the only code a new surface adds. |
| 6 | JIRA with a person | Learning-plane poll. Proposals wait for an approver who did not draft them. |
| 7 | The customer acts | Route plus prefill, or a command in the closed command list. |
| 8 | Resolve in the session | Catalogue, rule, fingerprint, and context run before any model call and before any RCA. |
| 9 | Many sources | Each source has one reader. The trail records which readers returned. A failed reader is a missing lamp, not a guessed fact. |

## 6. Regions, identity, and failure

| Topic | Choice |
|---|---|
| Regions | asia-south1 active, asia-south2 standby. Case data, Aerospike, and Neev calls stay in India. |
| Compute | GKE Autopilot for the Go services. Pods have no public address. Mesh mTLS. |
| Edge | The bank edge the apps already use. CQR does not add a second WAF or a second login. |
| Identity | Workload Identity per service. The Neev credential lives only on `cqrs-model-gateway`. The Drishti credential lives only on `cqrs-evidence`. Aerospike and PostgreSQL credentials do not exist on `cqrs-agent`. |
| Keys | CMEK. Secrets in Secret Manager. |
| Customer wait | Functional and rule outcomes within 1.5 s at P95. Known technical within 2.5 s. A gated safe RCA that the customer is waiting on, within 6 s, otherwise the case becomes async. Ticket reference within 8 s. Past that, the client shows the safe holding sentence and the reference arrives on the case. |
| Dependency down | Status read down forces `DO_NOT_RETRY` on a payment module. Drishti down or sanitiser reject uses the category template and still tickets if the decision already required a ticket. Neev down uses the template. Aerospike down: the orchestrator reads the last published rule and module generation from PostgreSQL and tightens rate limits. It does not skip the payment-status gate. |
| Kill switch | `cqrs-api` returns the complaint route and writes no case. The banner is served from Aerospike and, at the edge, from the cache in front of it. |

## 7. Extending to another system

A new surface is an adapter. It is not a fork of the engine.

| To add | Work |
|---|---|
| Another channel that already has a session | Implement the client contract in [CN-11-Contracts.md](CN-11-Contracts.md). Send `MBR` or `NB` for the log estate the journey actually ran on. |
| Another product module | Insert a module row, off. Write a use case. Approve it. Publish at 10 percent. |
| Another ticket owner, the way BBPS is alerted | An owner hint on `NOT_OURS` and a destination in the ticket adapter. No new resolution service. |
| Another language | Approved templates for that locale. The module stays off for that locale until the templates exist. |

FD, RD, deposits origination, fund transfer as a product agent, and statement origination stay outside this engine. They are the other agents on the bank orchestrator. This engine classifies a servicing problem and, when the subject is one of those product journeys, returns `OUT_OF_SCOPE`.
