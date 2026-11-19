# CQRS — End-to-end architecture

**Customer Query Resolution System for Mobile Banking and Internet Banking, with an internal RCA plane that never faces the customer**

| Field | Value |
|---|---|
| Document | CQRS end-to-end architecture |
| Version | 1.1 |
| Status | Draft for architecture review |
| Date | 28 October 2026 |
| Classification | Internal |
| Parent | `CQRS-HLD.md` v1.3 and `CQRS-LLD.md` v1.3. Those documents remain the requirement and implementation baseline. This document is the diagrammed system view. Deploy names are HLD §9.4. |
| Scale baseline (given) | 5 crore customers, 2 crore daily logins, 65+ MB/NB/Common Services. A login is not a CQRS request. HLD v1.4 |
| Platform | GKE, Cloud SQL, Memorystore, Pub/Sub, BigQuery, Cloud Logging, Cloud Storage, Secret Manager, Cloud KMS. Model calls go only to **Neev AI Models**. Raw logs and engineer RCA stay in **Drishti**. |

> **Labelling.** **FACT** is given by the estate or the parent HLD. **DESIGN DECISION** is binding here. **ASSUMPTION** must be validated. **OPTION** is not adopted unless named. This document does not invent GCP list prices, measured throughput, or a claim that the platform has zero failures.

---

## 1. Executive summary

CQRS is the customer-facing product that explains a failed or confusing Mobile Banking or Internet Banking journey and, when needed, raises a CRM case and a ServiceNow incident. It is also built with the CQRS pattern: a Query plane answers, a Command plane records tickets, feedback and complaints. Neither plane posts a payment, reverses a payment, or writes to core banking.

Two planes stay apart.

| Plane | Who uses it | What it may see |
|---|---|---|
| Customer plane (`cqrs` namespace) | MB app, NB web, and a contact-centre read of the sentence the customer already saw | Sanitised category, approved template, transaction **status** from the payment system of record, frozen customer sentence |
| Internal plane (`drishti` namespace) | SRE, engineering, production support | Raw logs, traces, stack context, dependency names, engineer RCA |

The customer plane does not query Cloud Logging or BigQuery. Drishti does, and only after a trigger gate, and only long enough to return a Safe RCA Object. Neev is called from `model-gateway` alone, on a small minority of requests, with hard token caps. A payment screen that failed is not treated as "please pay again" until the transaction-status API says the debit did not happen.

Logical roles stay a fixed tool catalogue (HLD DD-06). From HLD v1.3 they are reached through one MCP server: `cqrs-orchestrator` owns the case, `cqrs-agent` is the only MCP client, and `cqrs-mcp` calls the tool service over gRPC (DD-19). Release 1 is CRM. Release 2 adds the SDK and an A2A call from the existing AI Banking orchestrator (DD-20). CQR does not call the other product agents. The RCA gate is code inside `cqrs-decision`, not its own service (DD-21).

---

## 2. Assumptions and design principles

### 2.1 Assumptions

| ID | Assumption | If it is wrong |
|---|---|---|
| A1 | 2–5 % of daily logins become a CQRS request. Capacity and cost use the high end, 10 lakh requests/day, about 500 requests/s on the resolution chain. The 100,000 requests/s ceiling is the banner cache only | Resize HPA and the Neev ceiling after Phase 0 telemetry |
| A2 | The payment domain already exposes a read-only transaction-status API keyed by transaction id **and** customer | CQRS cannot ship payment modules until that API exists. There is no fallback that tells the customer to pay again |
| A3 | Correlation ID is already propagated on in-scope MB/NB journeys | Phase 0 is an audit and a fix, not a CQRS feature that invents ids |
| A4 | Neev is a private in-region HTTP API with a small classifier, a small generative model, an embedding model, and usage metadata. Server-side prompt logging can be switched off | The adapter stays a stub. No public model endpoint is introduced |
| A5 | CRM and ServiceNow accept idempotent create and signed status callbacks | Tickets stay provisional (`CQR-…`) until they do |
| A6 | Drishti can return a Safe RCA Object in 2.5 s P95 when the gate opens | CQRS completes asynchronously and still answers with a safe template |
| A7 | Grievance TAT duration is set by Compliance (`GRIEVANCE_TAT`). It is not hard-coded from a statute in this document | The clock still starts once; only the due time changes |

### 2.2 Principles

1. **Customer safety before completeness.** A missing fact becomes "we are still confirming", not a guessed cause.
2. **Money state comes from the payment system of record**, not from logs, not from BigQuery, and not from a model.
3. **Drishti is internal.** CQRS consumes sanitised output only (HLD DD-01).
4. **Deterministic before model.** Catalogue, rules, fingerprint, in-process classifier, then Neev.
5. **The model proposes language. It does not decide money, category, or ticket creation, and it executes nothing.**
6. **CQRS is applied where read and write workloads differ** (explanations versus tickets). It is not applied to core banking.
7. **Every object access is authorised.** A transaction id in the request body is not proof of ownership.
8. **Cost is a gate.** Unbounded log scans, per-request embeddings, prompt logging, and workload `DATA_READ` audit logs are rejected designs.
9. **The sentence shown to the customer is frozen** (HLD DD-18).
10. **A path to a human remains** on success, failure, degrade, and kill switch.

---

## 3. End-to-end system overview

Release 1: CRM submits the issue with FPN `MBR` or `NB`, the correlation id, and, for a payment, the transaction id. `cqrs-api` proves the caller. `cqrs-orchestrator` dedups. `cqrs-agent` asks MCP for classification, context, a known pattern, and health. On a payment module, `cqrs-context` reads transaction status **before** any RCA and **before** any retry sentence. Release 2 uses the same path from the SDK, and from the AI Banking orchestrator over A2A.

If the debit is pending, unknown, reversed, or the status API fails, the composer returns a frozen "do not pay again" or success/reversal sentence and stops. If the debit did not happen, the RCA gate decides whether Drishti may run. Drishti queries its own summaries and, only when the gate says so, a bounded log lookup, then returns a Safe RCA Object. The composer renders an approved template. Neev may paraphrase that template only when the flag is on, the money state allows it, and the cache misses. Tickets are written asynchronously through an outbox. The contact centre later reads the frozen sentence. Engineers use Drishti, not CQRS, for stack-level RCA.

```text
Customer channels
  -> edge (identity, mask, limit)
    -> CQRS query plane (classify, payment status, gate, explain)
      -> payment system of record (status only)
      -> Drishti safe API (sanitised RCA only, and only if the gate opens)
      -> Neev (language only, rare)
    -> CQRS command plane (ticket, complaint clock, feedback)
      -> CRM and ServiceNow
Drishti, off to the side
  -> Cloud Logging, BigQuery, traces, summary tables
  -> never returned raw to the customer plane
```

What is intentionally **not** in this path: an agent that writes a reversal, a vector search used as the transaction lookup, a direct BigQuery query from the app, MCP on the customer hot path, and a separate deployable process per agent role.

---

## 4. Diagram A — Overall architecture

Diagram A is split so a design review can read it. A1 is the context. A2 is the customer plane. A3 is the internal evidence plane. A4 is how the logical agents call tools without becoming a mesh.

### 4.1 Diagram A1 — Context and trust boundaries

```mermaid
flowchart TB
  subgraph CH["1 Customer and channel"]
    MB["Mobile Banking app and CQR SDK"]
    NB["Internet Banking web and CQR SDK"]
    CC["Contact-centre desktop"]
    EN["Drishti engineering console"]
  end
  subgraph EDGE["2 Edge and security"]
    GLB["GLB, WAF, NGINX, Istio ingress"]
    GW["cqrs-gateway: JWT, device bind, mask, rate limit, fraud guard"]
  end
  subgraph QPLANE["3 CQRS query and command"]
    Q["Query plane /v1/cqrs/q"]
    C["Command plane /v1/cqrs/c"]
  end
  subgraph BANK["5 Banking domain, system of record"]
    PAY["Payment, beneficiary, card, bill-pay services"]
    STS["Transaction-status API, read only"]
    RULES["Business-rules services"]
    CORE["Core banking and payment networks"]
  end
  subgraph INT["Internal evidence plane"]
    SAFE["drishti-safe-api"]
    DRI["Drishti RCA and summaries"]
  end
  subgraph ACT["9 Response and action"]
    CRM["CRM"]
    SNOW["ServiceNow"]
  end
  subgraph GOV["10 Governance"]
    IAM["Workload Identity, Secret Manager, KMS, audit"]
  end

  MB -->|"sync HTTPS, channel JWT"| GLB
  NB -->|"sync HTTPS, channel JWT"| GLB
  GLB --> GW
  GW -->|"sync gRPC"| Q
  GW -->|"sync gRPC, idempotency key"| C
  Q -->|"sync read, txn id plus customer hash"| STS
  Q -->|"sync read"| RULES
  Q -->|"sync or async, Safe RCA only"| SAFE
  STS --> PAY
  PAY --> CORE
  RULES --> PAY
  SAFE --> DRI
  C -->|"async outbox"| CRM
  C -->|"async outbox"| SNOW
  CC -->|"sync read, frozen sentence"| C
  EN -->|"internal only"| DRI
  Q --> IAM
  C --> IAM
  DRI --> IAM
```

**How to read A1.** The customer never has an arrow to Drishti, BigQuery, or core banking. The contact centre has an arrow to the Command/read API for the frozen sentence, not to Drishti. Engineers have an arrow to Drishti only. Payment services remain the source of truth; CQRS holds a status snapshot only inside one resolution.

**Failures.** Gateway auth failure returns 401/403 and does not call the query plane. Status API failure becomes `PENDING_UNKNOWN` (no retry). Drishti failure degrades to an approved category template and can still ticket. CRM failure returns a provisional reference and retries from the outbox.

### 4.2 Diagram A2 — CQRS query plane, command plane, and stores

```mermaid
flowchart LR
  GW["cqrs-gateway"]
  subgraph QUERY["Query plane"]
    IN["cqrs-intake"]
    IT["cqrs-intent"]
    RS["cqrs-resolution"]
    GT["cqrs-rca-gate"]
    EX["cqrs-explain"]
    KN["cqrs-knowledge"]
    RL["cqrs-rules"]
    MG["model-gateway"]
  end
  subgraph CMD["Command plane"]
    TK["cqrs-ticket"]
    LN["cqrs-learning"]
    PR["cqrs-projection-workers"]
    AD["cqrs-admin"]
  end
  subgraph STORE["7 CQRS stores"]
    RD[("Redis")]
    PG[("Cloud SQL and pgvector")]
    PS["Pub/Sub"]
  end
  NV["Neev AI Models"]
  SAFE["drishti-safe-api"]
  STS["Transaction-status API"]

  GW -->|"sync"| IN --> IT --> RS
  RS --> GT
  RS -->|"sync read"| STS
  RS --> RL
  RS --> KN
  RS --> EX
  EX -->|"rare sync"| MG --> NV
  GT -->|"only if run=true"| SAFE
  RS -->|"outbox"| PS --> TK
  PS --> LN
  PR --> PG
  IN --> RD
  IN --> PG
  EX --> PG
  AD --> PG
  KN --> PG
```

**Why these are separate services.** Intake, intent, resolution and explain scale with customer traffic and stay stateless. Ticket, learning and projections are asynchronous and must not sit on the P95 path. `model-gateway` is its own service so that the Neev credential and the token budget exist in one place. Knowledge is separate so embedding batch jobs do not deploy with the hot path.

**Why the arrows stop where they do.** Explain calls Neev. Resolution does not. The RCA gate calls Drishti. Intent does not. Projections read summary tables (section 7); they are not on this diagram's hot path.

### 4.3 Diagram A3 — Observability, retrieval, and response

```mermaid
flowchart TB
  subgraph MS["Banking microservices on GKE"]
    APP["Go and Java services"]
  end
  subgraph TEL["6 Collection"]
    OTEL["OpenTelemetry SDK and collector"]
    RED["Redaction before export"]
  end
  subgraph GCP["Telemetry and analytical stores"]
    CL["Cloud Logging"]
    BQR[("BigQuery raw logs, Drishti")]
    BQS[("BigQuery cqrs_summary")]
    GCS[("Cloud Storage archive")]
    PSP["Pub/Sub domain events"]
  end
  subgraph RCA["8 Retrieval inside Drishti"]
    IDX["Correlation and fingerprint index"]
    SUM["15-minute summary pipeline"]
    ENG["RCA engine, bounded queries"]
    SAN["Sanitizer"]
  end
  subgraph RESP["9 Customer response"]
    COMP["Response composer"]
    VAL["Forbidden-term and schema validator"]
    FRZ["Frozen statement row"]
  end

  APP -->|"traces, metrics, redacted logs"| OTEL --> RED
  RED --> CL
  RED --> PSP
  APP -->|"transaction outcome events"| PSP
  PSP --> BQR
  CL --> BQR
  BQR --> SUM --> BQS
  SUM --> IDX
  ENG -->|"partition-pruned read"| BQS
  ENG -->|"targeted read, budget capped"| BQR
  ENG --> CL
  ENG --> SAN --> COMP --> VAL --> FRZ
  BQR --> GCS
```

The operational source of truth is the banking service's own database, reached by CQRS only through the transaction-status API. BigQuery and Cloud Logging are evidence stores. `cqrs_summary` and Cloud SQL are derived read models. None of those is allowed to override a `SUCCEEDED` or `PENDING` status from the payment API.

### 4.4 Diagram A4 — Agent roles and tools

```mermaid
flowchart TB
  ORCH["cqrs-orchestrator"]
  AG["cqrs-agent"]
  MCP["cqrs-mcp"]
  subgraph TOOLS["Tool services, gRPC from MCP"]
    INT["cqrs-intent"]
    CTX["cqrs-context"]
    DEC["cqrs-decision, rules and gate"]
    KN["cqrs-knowledge"]
    EV["cqrs-evidence"]
    GD["cqrs-guidance"]
    TK["cqrs-tickets"]
  end
  MG["cqrs-model-gateway"]
  NEEV["Neev"]

  ORCH --> AG -->|MCP| MCP
  MCP --> INT & CTX & DEC & KN & EV & GD & TK
  INT --> MG
  GD --> MG
  MG --> NEEV
```

The agent shares a deadline and a step cap of 3 with the orchestrator. `cqrs-mcp` enforces the allow-list before the gRPC call. There is no arrow from the agent to Neev, to Postgres, or to a payment command API. Intent and guidance reach Neev only through `cqrs-model-gateway`.

---

## 5. Diagram B — Customer query sequence

Scenario: release 2, a logged-in customer asks "Why did my payment fail?" Release 1 is the same sequence with CRM in place of the app. The caller is not trusted as the owner of the transaction id until `cqrs-api` binds the session and `cqrs-context` confirms the pair.

```mermaid
sequenceDiagram
  autonumber
  actor C as Customer
  participant App as MB or NB
  participant API as cqrs-api
  participant OR as cqrs-orchestrator
  participant AG as cqrs-agent
  participant MCP as cqrs-mcp
  participant CTX as cqrs-context
  participant DEC as cqrs-decision
  participant DR as drishti-safe-api
  participant GD as cqrs-guidance
  participant MG as model-gateway
  participant TK as cqrs-tickets

  C->>App: Why did my payment fail
  App->>API: POST /v1/cqrs/q/resolve, JWT, FPN, correlationId, transactionId
  API->>API: Token, mask, rate limit
  alt Token invalid
    API-->>App: 401, no downstream call
  else Accepted
    API->>OR: gRPC
    OR->>OR: Dedup, else return the frozen sentence
    OR->>AG: Run episode
    AG->>MCP: classify_issue and get_context
    MCP->>CTX: gRPC status read, 400 ms, no retry
    alt Not owner
      CTX-->>AG: Not found for this customer
      AG-->>App: 403, no RCA
    else Pending, unknown, or status API down
      AG->>MCP: render_guidance
      MCP->>GD: PENDING template, paraphrase off
      GD-->>App: Do not pay again
    else Succeeded
      AG->>MCP: render_guidance
      MCP->>GD: Success template
      GD-->>App: Payment succeeded
    else Reversed
      AG->>MCP: render_guidance
      MCP->>GD: Reversal template
      GD-->>App: Payment was reversed
    else Not debited
      AG->>MCP: decide
      MCP->>DEC: Rules and C1 to C7
      alt Gate suppresses
        DEC-->>AG: run false
        AG->>MCP: render_guidance
      else Gate returns run
        AG->>MCP: get_safe_rca
        MCP->>DR: Via cqrs-evidence, 2.5 s
        alt In budget
          DR-->>AG: Safe RCA object
        else Deadline exceeded
          AG-->>App: 202 poll
          DR-->>AG: Safe RCA later, or sanitize failure
        end
        AG->>MCP: render_guidance
        opt Paraphrase flag and cache miss
          GD->>MG: gRPC
          MG->>MG: Neev, capped, no retry on timeout
        end
      end
      GD->>GD: Forbidden-term check, then freeze
      GD-->>App: Customer message
      opt Ticket required
        AG->>MCP: propose_ticket
        MCP->>TK: Async outbox
        TK-->>App: Provisional reference
      end
    end
  end
```

### 5.1 Step-by-step

| Steps | Sync or async | Why it exists | On failure |
|---|---|---|---|
| 1–4 | Sync | The channel must not invent a correlation id, and the gateway must bind the session before any read | 401/403/429. Complaint link still rendered by the app from a local string |
| 5–7 | Sync | Dedup and catalogue avoid a model call and a log query | Redis down: skip dedup, continue. Catalogue miss: continue as unknown |
| 8–9 | Sync | Ownership and money state. This is the BOLA check and the double-debit check | Not owner: 403. Timeout: pending copy, `shouldRetry=false` |
| 10–13 | Sync | Terminal money states need no investigation | Composer or template store down: last-known approved generic sentence, still frozen, still no retry on a payment |
| 14–20 | Sync, then async if Drishti is slow | RCA is expensive and optional | Gate or Drishti down: category template, `degraded=true` |
| 21–23 | Sync, skippable | Paraphrase is cosmetic | Timeout or schema fail: original template. No second Neev call |
| 24–26 | Sync response, async ticket | The customer must not wait for CRM | Outbox retries. Provisional reference |

Ambiguous investigation means the gate ran, evidence was insufficient, or the sanitizer failed. The customer sentence stays the unknown-technical template. The finding recorded internally is `UNKNOWN`, not a guessed cause. A ticket is offered. The model is not asked to fill the gap.

---

## 6. Diagram C — Data and observability pipeline

```mermaid
flowchart LR
  subgraph SRC["Operational source of truth"]
    DB[("Payment and account databases")]
    API["Domain APIs including transaction status"]
  end
  subgraph APP["Services"]
    MS["Microservices"]
  end
  subgraph BUS["Event and telemetry"]
    OT["OTel collector"]
    BUSP["Pub/Sub cqrs and domain topics"]
    DLQ["Dead-letter topics"]
  end
  subgraph ANAL["Analytical and archive, not source of truth"]
    CL["Cloud Logging"]
    BQ[("BigQuery partitioned")]
    GCS[("GCS archive")]
  end
  subgraph DER["Derived, rebuildable"]
    SUM["Summary pipeline"]
    PG[("CQRS Cloud SQL read models")]
    RD[("Redis cache")]
  end

  DB --> API
  MS -->|"write path, own DB transaction"| DB
  MS -->|"redacted logs and traces"| OT --> CL
  MS -->|"outcome events"| BUSP --> BQ
  CL -->|"sink, sampled and filtered"| BQ
  BQ --> SUM --> PG
  SUM --> BQ
  BQ -->|"expiry"| GCS
  BUSP -->|"5 attempts"| DLQ
  API -->|"sync read on a CQRS request"| PG
  PG --> RD
```

### 6.1 What each store is for

| Store | Holds | Does not hold | Access |
|---|---|---|---|
| Domain database | Posted payment, beneficiary, ledger state | Customer-facing copy | Owning service only |
| Transaction-status API | Current status for one authorised customer and transaction | Log text | CQRS resolution, sync, 400 ms |
| Cloud Logging | Operational logs after redaction and exclusion | The customer's explanation | Drishti, and only on a triggered investigation |
| BigQuery raw | Transaction outcomes, interface outcomes, log extracts Drishti chooses to retain | The ledger | Drishti jobs with partition filter and byte cap |
| BigQuery `cqrs_summary` | 15-minute fingerprints, module rollups, partner status, correlation lookup | Raw payloads | Projection workers |
| Cloud SQL | Resolutions, frozen sentences, tickets, catalogue, templates, audit | Logs | CQRS services |
| Redis | Dedup, rate limits, RCA cache, Neev exact cache, banners | Cross-customer payloads. Keys include customer hash or fingerprint, never a bare transaction id shared across customers | CQRS |
| GCS | Compressed archive after hot retention | Hot query path | Compliance and Drishti rebuild |
| Pub/Sub | Domain events and CQRS outbox | Large log bodies. 8 KB cap on CQRS topics | Consumers with their own subscriptions |

### 6.2 Identifiers that must travel together

| Identifier | Created by | Purpose |
|---|---|---|
| `correlation_id` | The channel call that failed. Required. Not invented by CQRS in production | Join UI error to backend logs |
| `transaction_id` | The payment service | Status lookup. Useless for authorisation without the customer hash |
| `journey_id` | The channel session flow (login → pay → result) | Reconstruct a multi-step journey when several correlation ids belong to one attempt |
| `trace_id`, `span_id` | OpenTelemetry | Engineer drill-down inside Drishti |
| `resolution_id` | CQRS intake, ULID | The customer conversation record |
| `event_id` | The producer, ULID or UUID | Idempotent consume |

Propagation is W3C `traceparent` plus the bank headers `X-Correlation-Id` and `X-Journey-Id`. A service that logs without them fails the Phase 0 audit for in-scope modules. CQRS rejects a resolve call with no correlation id (`CQRS-4001`) and the app shows the static safe string.

### 6.3 Retention, retries, access

| Control | Rule |
|---|---|
| Hot BigQuery | Partition expiry 30 days, `require_partition_filter=true` |
| Archive | GCS after the hot window, compressed, CMEK, 90+ days or the compliance figure, whichever is longer for audit |
| CQRS audit and frozen sentence | 180 days online for the CERT-In window, then archive. Erasure tokenises direct identifiers and does not rewrite the sentence during that window (HLD §16.1) |
| Pub/Sub | CQRS retention 1 day. Dead-letter after 5 attempts. Alert, do not retry forever |
| Redaction | At the process, before export. Mask mobile, account, PAN, card, email. Do not persist raw request bodies |
| Access | Drishti raw datasets are not granted to the CQRS service accounts. Projection SA can `SELECT` listed columns of `cqrs_summary` only |

---

## 7. Diagram D — Automated RCA workflow

This workflow runs **inside Drishti** when the CQRS gate returns `run=true`, and also when an engineer starts an investigation from the Drishti console. The customer plane only sees the sanitised result of the last step.

```mermaid
flowchart TD
  S["1 Query or incident"] --> ID["2 Extract correlation, journey, transaction, time window"]
  ID --> AZ{"3 Authorised?"}
  AZ -->|no| DENY["Stop. No evidence read"]
  AZ -->|yes| LOC["4 Lookup correlation index and fingerprint"]
  LOC --> MISS{"Index hit?"}
  MISS -->|no| UNK["Cause UNKNOWN. Do not scan the raw table"]
  MISS -->|yes| GET["5 Bounded log and trace read inside the partition and byte cap"]
  GET --> GAP{"6 Evidence missing?"}
  GAP -->|yes| PART["Mark PARTIAL. One widened window, still capped"]
  GAP -->|no| GRAPH["7 Reconstruct dependency path from spans and interface events"]
  PART --> GRAPH
  GRAPH --> CLS["8 Classify business, technical, integration, infrastructure, or unknown"]
  CLS --> CAND["9 Candidate causes from rules, not from free text"]
  CAND --> VAL{"10 Each cause has evidence?"}
  VAL -->|no| DROP["Drop the candidate"]
  VAL -->|yes| CONF{"11 Enough evidence?"}
  DROP --> CONF
  CONF -->|confirmed| OK["CONFIRMED cause"]
  CONF -->|probable| PRB["PROBABLE cause"]
  CONF -->|not enough| UNK
  OK --> SAN["12 Sanitize"]
  PRB --> SAN
  UNK --> SAN
  SAN --> OUT{"Audience"}
  OUT -->|customer gate| CUST["Safe object: category, template key, retry flag, ticket flag"]
  OUT -->|engineer| INT["Internal report with services and spans"]
  CUST --> HUMAN{"13 Ticket or engineer follow-up?"}
  HUMAN -->|yes| TKT["CRM and ServiceNow, safe summary plus correlation id"]
  HUMAN -->|no| DONE["Return"]
  TKT --> LEARN["14 Store fingerprint stats and feedback"]
  DONE --> LEARN
  INT --> LEARN
```

### 7.1 Cause grades

| Grade | Meaning | Customer wording | Ticket |
|---|---|---|---|
| CONFIRMED | A rule fired and the cited evidence is present (status code, fingerprint, partner-health row) | The approved template for that safe reason | Per template |
| PROBABLE | More than one candidate remains, or a signal is stale | Generic technical template. The probable cause is **not** spoken as fact | Yes if severity is high |
| UNKNOWN | No index hit, sanitizer failed, or evidence contradicts itself | "We are checking" / unknown-technical template | Yes if the customer asks or policy says so |
| BUSINESS | Catalogue or rules (insufficient balance, limit, cooling, KYC) | Functional template | No, unless the customer raises a complaint |

PROBABLE and UNKNOWN must not be upgraded by Neev. The model never assigns the grade.

### 7.2 What "bounded" means

A Drishti read includes `correlation_id` or `fingerprint`, a time window defaulting to the journey window plus a configured margin, a partition filter, a column list, and `maximum_bytes_billed`. A dry run that exceeds the cap does not submit the job. A missing correlation id does not expand into a customer-wide scan. The investigation stops as UNKNOWN.

---

## 8. Diagram E — Deployment and infrastructure

```mermaid
flowchart TB
  subgraph EDGEZ["Edge, untrusted to trusted"]
    GLB["Cloud Load Balancing and WAF"]
    ING["Istio ingress, private GKE"]
  end
  subgraph R1["asia-south1 primary"]
    subgraph NSQ["namespace cqrs"]
      GWW["gateway, intake, intent, resolution, gate, explain, knowledge, rules"]
      CMDW["ticket, learning, projection, admin"]
      MGW["model-gateway"]
    end
    subgraph NSD["namespace drishti"]
      SAFEW["safe-api"]
      ENGW["RCA workers"]
    end
    subgraph DATA["Managed data"]
      SQL[("Cloud SQL HA")]
      RED[("Memorystore")]
      PSB["Pub/Sub"]
      BQB[("BigQuery")]
      CLB["Cloud Logging"]
      GCSB[("Cloud Storage")]
    end
    SEC["Secret Manager and KMS"]
    MON["Managed Prometheus, Trace, alerting"]
  end
  subgraph R2["asia-south2 standby"]
    MIN["CQRS at minimum replicas, no Neev traffic until failover"]
    SQL2[("Cloud SQL replica")]
  end
  NEEV["Neev private endpoint, PSC"]
  BANK["Existing banking namespaces and core"]

  GLB --> ING --> GWW
  GWW --> CMDW
  GWW --> SQL
  GWW --> RED
  CMDW --> PSB
  MGW --> NEEV
  GWW -->|"Safe API only"| SAFEW --> ENGW
  ENGW --> BQB
  ENGW --> CLB
  BQB --> GCSB
  GWW --> SEC
  MGW --> SEC
  GWW --> MON
  SQL -.-> SQL2
  ING -.-> MIN
  GWW -->|"status and rules, sync"| BANK
```

### 8.1 Boundaries

| Boundary | Rule |
|---|---|
| Network | Private cluster, no public node IPs. Egress allow-list: CRM, ServiceNow, Neev via Private Service Connect, payment-status and rules APIs. No Cloud NAT path to a public model |
| Namespace | `cqrs` cannot call Drishti except `drishti-safe-api`. AuthorizationPolicy names the resolution service account |
| Data | CQRS service accounts have no BigQuery job-user on raw datasets and no Cloud Logging read |
| Secret | Neev credential mounted only on `model-gateway`, CSI driver, not fetched per request |
| Sensitive data | Prompts and completions are not a log sink. Predict request logging off |
| DR | Active-passive. RPO ≤ 5 min and RTO ≤ 30 min are **proposed targets** (HLD §17.4), to be confirmed by a drill. Standby does not call Neev while idle |

Managed Cloud SQL, Memorystore, Pub/Sub, BigQuery and Cloud Logging are used because operating them as VMs would add a platform the bank already has. Drishti's summary jobs stay on the existing batch/Dataflow estate rather than a new CQRS cluster. A self-managed vector database is an option only if pgvector latency or size fails the SLO; it is not day-one scope.

Banking microservices stay in their current namespaces. This design does not move them.

---

## 9. Component inventory

Fields are split into two tables per layer so the inventory stays reviewable. Deployable names are HLD §9.4. A logical role in §13.1 is not an extra agent. The tool that implements it is one of the services below.

### 9.1 Channels and edge

| Component | Responsibility | Inputs | Outputs | Technology | Communication |
|---|---|---|---|---|---|
| MB CQR SDK | Render Ask CQR, send failure context, poll, show complaint action | Channel session, correlation id, transaction id | Resolve request, local pending string when offline | TypeScript in React Native | HTTPS |
| NB CQR SDK | Same for Internet Banking | Same | Same | TypeScript in React | HTTPS |
| Contact-centre view | Show the frozen sentence for a case the agent is allowed to open | CRM session, CRM reference | Statement DTO, no RCA | Existing CRM screen calling CQRS | HTTPS internal |
| Drishti console | Engineer investigation | Staff SSO | Internal RCA report | Existing Drishti UI | HTTPS internal |
| GLB, WAF, Istio ingress | Terminate edge TLS, filter, route | Internet TLS | Mesh request | GCP LB, Cloud Armor, ASM | HTTPS |
| cqrs-api | Prove identity, mask, limit, FPN, route query vs command. Release 1 caller is CRM | CRM token or channel JWT, body | gRPC to the orchestrator | Go | HTTPS in, gRPC out |

| Component | State | Security | Scaling | Failure handling | Cost | Observability |
|---|---|---|---|---|---|---|
| SDKs | Last resolution id on device | Token from the channel session. No CQRS secret in the app | N/A | Offline payment copy is "do not pay again" | No log line per render | Client error beacon, sampled |
| Contact-centre view | None | SSO role `agent`. CRM entitlement checked before the call | With CRM | 404 if the case is not theirs | One read | Audit of each read |
| Drishti console | None | Staff SSO, not a customer token | Existing | Existing | Existing | Existing |
| Edge | None | WAF rules, TLS | Managed | Bank standard | LB and WAF, sample denied traffic at 100%, allowed at 1% | Edge logs sampled |
| cqrs-api | Redis rate buckets | CRM principal or JWT `sub` is the only customer id. Body customer id ignored | HPA, min HA floor | Auth down: 503, never skip auth. Redis down: local conservative limit | CPU. One INFO line per request | `cqrs_requests_total`, latency |

### 9.2 Query and command services

| Component | Responsibility | Inputs | Outputs | Technology | Communication |
|---|---|---|---|---|---|
| cqrs-orchestrator | Persist request, dedup, F7, deadline. Was intake plus the workflow | Normalised request | resolution id, cache hit or continue | Go | gRPC. A2A in release 2 |
| cqrs-agent | Bounded loop, step cap 3. Only MCP client | Case | Tool plan and final decision | Go | gRPC in, MCP out |
| cqrs-mcp | Fixed tool catalogue and authz | MCP tool call | gRPC to the owner | Go | MCP in, gRPC out |
| cqrs-intent | Catalogue, fingerprint, in-process classifier | Request | IntentDecision | Go, embedded classifier | gRPC. Neev via model gateway |
| cqrs-context | Ownership check and DD-17 status read | Transaction id, customer reference, FPN | MoneyMovement | Go | gRPC to the status API, 400 ms |
| cqrs-decision | Rules adapter and C1–C7 / F1–F7. Was rules and rca-gate | Intent, context, pattern, health | Decision, run or suppress | Go | gRPC to Common Services for rules |
| cqrs-guidance | Template render, optional paraphrase, validate, freeze. Was explain | Decision, locale, audience | Frozen sentence | Go | gRPC. Paraphrase via model gateway |
| cqrs-knowledge | Search sanitised chunks | Masked context | Safe snippets | Go, pgvector | gRPC |
| model-gateway | Only Neev client. Caps, cache, budget | Classify or paraphrase or batch embed | Structured output or BUDGET_EXHAUSTED | Go | gRPC in, HTTPS to Neev |
| cqrs-ticket | Execute ticket decision, dedup, complaint clock | Outbox event | CRM and SNOW ids | Go | Pub/Sub, REST |
| cqrs-learning | Feedback and promotion proposals | Outcome events | Stats, HITL proposal | Go | Pub/Sub |
| cqrs-projection-workers | Rebuild read models | Summary tables | Cloud SQL rows | Go | Scheduled, BigQuery read |
| cqrs-admin | Catalogue, templates, flags, kill switch, HITL | Staff actions | Config | Go | HTTPS, SSO |

| Component | State | Security | Scaling | Failure handling | Cost | Observability |
|---|---|---|---|---|---|---|
| intake, intent, resolution, gate, explain | Stateless. State in Redis/SQL | Workload Identity. mTLS | HPA on CPU and in-flight | Timeouts in LLD §11. Degrade to template | CPU. Avoid Neev and Drishti | Trace per hop, correlation id attribute |
| rules client | Cache of snapshots | Reads rules, writes nothing | HPA | Stale snapshot, mark degraded | Negligible | Rule snapshot id on the decision |
| status client | None | Calls with server-side customer hash. 403 if the pair does not match | Bulkhead so a slow payments API cannot consume all resolution threads | No retry. Map error to PENDING_UNKNOWN | One read per payment request, skipped when a banner is active | Timeout rate, breaker |
| knowledge | Vectors in SQL | Only rows with `sanitized_by_version` | HPA, batch embeds elsewhere | Skip personalisation | Storage of embeddings, not request-path embed calls | Search latency |
| model-gateway | Redis budget and exact cache | Sole Neev identity. PII pre-check. Prompt not stored | HPA with a small max and a token smoother | Shed to template at budget or timeout. No timeout retry | Neev tokens. See §17 | Tokens by tier, cache hit, drift vs invoice |
| ticket | Outbox rows | Idempotency key. Consent stored | Consumer scale | Retry 5, then DLQ. Provisional reference | CRM/SNOW per case. Dedup and banner collapse | Dedup rate, DLQ |
| learning, projection | Checkpoints | Projection SA limited to summary columns | Min replicas, spot acceptable | Skip job if dry run exceeds byte cap | BigQuery bytes | Bytes billed, jobs skipped |
| admin | Config rows | SSO, four-eyes on approve | Small fixed | Last-known flags in memory | Low | Audit of every mutation |

### 9.3 Logical agent roles (inside cqrs-resolution)

| Component | Responsibility | Inputs | Outputs | Technology | Communication |
|---|---|---|---|---|---|
| Policy check | Allow or deny the next tool | Role, tool name, plane | Allow or deny | OPA, embedded | In-process |
| Functional role | Business-rule outcomes | Intent, rules | Functional decision | Go | In-process |
| Technical role | Status, gate, safe RCA | Intent, status | Technical decision | Go | In-process, then gRPC tools |
| Knowledge role | Retrieve sanitised snippets | Context | Snippets or empty | Go | gRPC to knowledge |
| Guidance role | Choose template id, never free text | Decision | Template id and vars | Go | In-process, then explain |
| Ticket role | Decide, not create | Decision, consent | Propose or skip | Go | Outbox |

| Component | State | Security | Scaling | Failure handling | Cost | Observability |
|---|---|---|---|---|---|---|
| All roles | Request-scoped memory only | Tool allow-list. No tool with `raw=true` | Scales with resolution pods | Step cap 3. Deadline. Then template | A role must not add a network hop | Decision trace lists role and tool, not payloads |

Independent deployment was considered and rejected for these roles. They share one deadline and one policy, and the bottleneck is status, Drishti and Neev, not role CPU. Splitting them would add mTLS, retries and loop risk. `cqrs-ticket` is a separate service because it is a slow external write, not because it is an agent.

### 9.4 Banking domain

| Component | Responsibility | Inputs | Outputs | Technology | Communication |
|---|---|---|---|---|---|
| Transaction-status API | Authoritative status | Transaction id and customer | Status code, debited flag | Existing payment service, Go or Java | Sync API |
| Business-rules services | Limits, cooling, KYC, memo | Customer and module | Rule result | Existing | Sync API |
| Payment and beneficiary services | Post and hold the transaction | Domain commands from the channel, **not from CQRS** | Ledger state | Existing | Existing |
| Core and payment networks | Settlement, NPCI, partner banks | From payment services | Scheme status | Existing | Existing |

CQRS has no command client for these services. Loan servicing is out of v1; the same status-before-advice rule applies if a later module can move money.

| Component | State | Security | Scaling | Failure handling | Cost | Observability |
|---|---|---|---|---|---|---|
| Status API | Source of truth | Must ignore a customer id supplied only by the caller and use the id CQRS derived from the JWT, and must check ownership | Existing | CQRS treats errors as pending | One indexed read | Payment-domain SLO, not CQRS's to redefine |
| Rules | Source of truth for the rule | Existing auth | Existing | CQRS uses last snapshot | Existing | Snapshot id |
| Core | Source of truth for money | Not reachable from the `cqrs` namespace | Existing | Existing | Existing | Existing |

### 9.5 Observability, RCA, stores, governance

| Component | Responsibility | Inputs | Outputs | Technology | Communication |
|---|---|---|---|---|---|
| OTel SDK and collector | Traces, metrics, export | Spans | Collector | OpenTelemetry | OTLP |
| Redaction | Strip PII before export | Log record | Redacted record | In-process plus collector processor | Library |
| Cloud Logging router | Ingest, exclude, sink | Logs | Buckets | GCP | Managed |
| Summary pipeline | Fingerprints and rollups | Raw analytical tables | `cqrs_summary` | Existing Dataflow or equivalent | Batch |
| Drishti RCA engine | Bounded investigation | Ids and window | Internal RCA | Existing Drishti | Internal |
| drishti-safe-api | Sanitize | Internal RCA | Safe RCA Object or SANITIZE_FAILED | Go | HTTPS/gRPC from resolution only |
| Redis | Ephemeral coordination | Keys in LLD §6.3 | Values | Memorystore | RESP |
| Cloud SQL | System of record for CQRS the product, not for money | Rows | Rows | PostgreSQL, pgvector | SQL |
| Pub/Sub | Reliable handoff | Events | Deliveries | Managed | Pull |
| BigQuery | Evidence and summaries | Jobs | Results | Managed | SQL jobs |
| GCS | Archive | Objects | Objects | Managed | API |
| CRM, ServiceNow | Cases and incidents | Safe summary, correlation id | References | Vendor APIs | HTTPS, OAuth |
| Neev | Model inference | Capped prompt | Tokens and structured text | Bank platform | Private HTTPS |
| Secret Manager, KMS | Secrets and CMEK | Workload identity | Secret bytes, keys | Managed | API, CSI |
| Audit sinks | Admin Activity, narrow human data-access | Audit events | Locked bucket | Cloud Logging | Managed |

| Component | State | Security | Scaling | Failure handling | Cost | Observability |
|---|---|---|---|---|---|---|
| Collector and Logging | Managed | No payload logging of prompts | Exclusions, 7-day app bucket | Drop debug rather than ingest it | Ingestion GB. Workload DATA_READ off (HLD §20.6) | GB per bucket |
| Summary pipeline | Watermarks | Dataset IAM | 15-minute batches | Pause on byte-cap breach | Scan of new partitions only | Bytes per job |
| RCA engine | Internal | Not callable by the customer plane | Drishti's own scale | CQRS does not retry past the deadline | Dominated by bytes billed. Gate is the control | Trigger vs suppress |
| safe-api | Stateless | Allow-list of one principal | HPA | Fail closed. Generic customer template | CPU | Rejection count |
| Redis | Volatile | AUTH, TLS, private | Memory sized to working set | Bypass cache, do not fail the request, except rate-limit which fails conservative | GB-hour | Hit ratio, evictions |
| Cloud SQL | Durable CQRS state | CMEK, private IP, per-service DB roles | HA, read replica if read SLO requires | Failover. Writers use outbox | vCPU, storage. No logs in tables | Connections, disk |
| Pub/Sub | Retention 1 day | Topic IAM | Managed | DLQ | Delivery count. One subscription per consumer | Backlog |
| BigQuery | Columnar evidence | CMEK, authorised views for summaries | On-demand with caps for CQRS. Slot reservation, if any, is Drishti's | Skip over-cap jobs | Bytes billed | Label `cqrs=projection` or `cqrs=rca` |
| Neev | External | PSC, no prompt log | Client bulkhead | Shed | Tokens | Usage export reconciled daily |
| Audit | Append-only | Locked admin-activity bucket | Low volume by policy | Re-apply exclusions if data-access GB spikes | GB of data-access, budgeted | `cqrs_data_access_gb_ingested` |

---

## 10. CQRS design and consistency model

### 10.1 Where the pattern is used

| Area | Pattern | Why |
|---|---|---|
| Customer explanations | Query plane. No write to money | Read-heavy, cacheable, safe to degrade |
| Tickets, complaints, feedback | Command plane. Idempotency key, outbox | Write-heavy, must not block the explanation, must not double-create |
| Catalogue, templates, banners | Conventional admin writes, read through cache | Low volume. CQRS would add a projection for no benefit |
| Payment posting, ledger, beneficiary save | **Not CQRS in this product.** Existing domain services keep their write model and their consistency | Money movement needs the domain's own transaction. An event-sourced rewrite is out of scope and is not required to explain failures |
| Drishti summaries | Projections. Rebuildable | 15-minute lag is acceptable for health and fingerprints. It is **not** acceptable as the payment status |

Event sourcing is not adopted. CQRS here means separate read and write APIs plus projections of operational facts. It does not mean the ledger is an event log.

### 10.2 Commands, events, consistency

| Topic | Rule |
|---|---|
| Command validation | Schema, idempotency key, consent on complaint, owner check. Business invariants for money stay in the payment service |
| Outbox | Ticket insert and outbox row share one Cloud SQL transaction. A publisher relays to Pub/Sub. Consumers are idempotent on `event_id` |
| Ordering | Per `resolution_id` or `ticket_id` ordering key. Not a global order |
| Duplicates | Redelivery returns the existing CRM reference. Complaint clock is not updated |
| Replay | Consumers tolerate replay. Projections rebuild from summary watermarks, not from re-reading raw logs into Postgres |
| Schema versions | Event type suffix `.v1`. Consumers reject unknown major versions to the DLQ. Additive fields are optional |
| Read-after-write for the customer | The resolve response **is** the write of the frozen sentence, returned in the same request. A following GET reads Cloud SQL, not a projection |
| Read-after-write for payment status | Always the status API, never the 15-minute summary |
| Projection failure | Last good read model remains. Staleness is flagged. It must not change a money sentence already frozen |
| Financial consistency | CQRS never commits a balance change. Eventual consistency of a fingerprint count is acceptable. Eventual consistency of "did the debit happen" is not, which is why status is synchronous |

---

## 11. Data-flow walkthroughs

### 11.1 Functional, no debit (insufficient balance)

Status API returns `FAILED` and not debited. Rules confirm the limit or balance. Gate suppressed. Template rendered. `shouldRetry` may be true only for a corrected retry (add funds), never a blind second submit of the same in-doubt payment. No Drishti. No Neev unless a free-text paraphrase is flagged. No ticket unless the customer complains.

### 11.2 UI error, payment actually succeeded

Status API returns `SUCCESS`. Composer selects the success template. RCA does not run. The customer is not told the payment failed.

### 11.3 Pending UPI

Status is `PENDING`, `DEEMED`, or the call times out. Sentence is "do not pay again". RCA skipped. Deep link is status, not a new payment. Banner active: skip the status call and still use the pending sentence.

### 11.4 Unknown technical, evidence found

Not debited, fingerprint unknown, frequency high. Gate opens. Drishti reads the correlation index and a capped query, sanitises, returns `DOWNSTREAM_DEPENDENCY` mapped to a partner-delay template. Retry is allowed only because money state is `NOT_DEBITED`. Ticket policy follows the template.

### 11.5 Unknown, evidence missing

Index miss. Drishti does not full-scan. Grade UNKNOWN. Customer gets the generic technical template. Ticket offered. Internal finding stored as unknown so the next similar fingerprint can be learned after HITL, not by the model.

### 11.6 Engineer investigation

Started in Drishti. Full spans and service names stay in that namespace. A CRM case carries only the correlation id so the engineer can pivot. The customer-facing sentence is not rewritten when the engineer later finds a richer cause.

### 11.7 Complaint

Command plane. Consent stored. `complaint_opened_at` set once. Dedup returns the same case and the same timestamp. Contact centre reads the frozen sentence.

---

## 12. High-volume retrieval and cost

### 12.1 What is written where

| Signal | Cloud Logging | BigQuery | Pub/Sub | Index |
|---|---|---|---|---|
| Health checks | Excluded | No | No | No |
| App debug | Not emitted in prod | No | No | No |
| Error with correlation id | Yes, Drishti project | Yes, partitioned | Only if a consumer needs it in near real time | correlation_id, time |
| Transaction outcome (ids, module, status, error class, no raw body) | Optional short line | Yes, the analytical copy | Yes, for summaries | transaction_id, customer hash, time |
| Interface / dependency outcome | Drishti policy | Yes | As Drishti already does | correlation_id |
| Trace | Trace store, 1% plus errors and RCA | Not a copy of every span | No | trace_id |
| CQRS decision | One gateway line. Frozen sentence in Cloud SQL | Daily aggregate, not the prompt | Resolution-completed event, no sentence body if it could contain free text beyond the template id | resolution_id |

Complete raw request and response bodies are not sent to Neev and are not required in BigQuery for CQRS. Drishti may keep redacted excerpts under its own policy.

### 12.2 Lookup path for one transaction

1. Authorise `(customer_hash, transaction_id)` at the status API.
2. Read status. Stop if money state is terminal for advice.
3. If RCA is allowed, read `correlation_lookup` and `fingerprint_summary` (indexed, small).
4. Only then may Drishti open a partitioned query whose predicates include the id and the day.
5. Cache the **Safe RCA Object** by fingerprint and correlation id, TTL from the object. Cache key includes the fingerprint, not a customer-visible blob shared across customers. A cache hit still re-checks that this customer was allowed to ask. The cache stores no raw log.

### 12.3 Three designs

| Design | How a question is answered | Fit at this volume |
|---|---|---|
| D1 Direct Cloud Logging | Each question runs a Logging query for the correlation id | Simple, and the wrong default. Query latency and ingestion/query cost grow with log volume. Logging is an operational store, not an investigation index. No status check, so it can also mis-advise a payment |
| D2 Direct BigQuery | Each question scans transaction and log tables | Works for an analyst with a byte cap. As the customer path it scans far more data than the answer needs, misses the cache and the gate, and puts a warehouse on the P95 |
| D3 Hybrid index plus targeted read | Status from the system of record. Summaries and correlation index for the common path. A capped, partition-pruned read only after the gate, inside Drishti, then a sanitised object | **Selected.** Exact lookup stays exact. The warehouse is not on the default path. The model never sees the scan |

Trade-off of D3: a brand-new error with no index row is UNKNOWN until the summary pipeline or a gated read catches it. That delay is accepted. Guessing from a full scan is not. D1 remains available to engineers inside Drishti for a single id during an incident, with a query quota, not to the customer path.

### 12.4 Controls that keep D3 bounded

Partition plus cluster, mandatory partition filter, column lists, dry run, `maximum_bytes_billed`, 15-minute incremental summaries, hot 30 days, archive after that, correlation index, RCA result cache, per-minute read limiter on Drishti, and no customer-wide predicate.

### 12.5 Illustrative cost identity

Prices are variables. They are not filled in, because a list price without a contract and a measured byte rate would be a false saving.

```text
daily_retrieval_cost =
    status_reads * cost_per_status_read
  + summary_job_bytes * price_per_byte_on_demand
  + gated_raw_bytes * price_per_byte_on_demand
  + log_gb_ingested * price_per_gb
  + data_access_gb * price_per_gb
  + neev_daily_inr
```

`neev_daily_inr` is the identity in HLD §20.2 (classify, paraphrase, cache-read, batch embed). `gated_raw_bytes` is zero when the gate does not open. `data_access_gb` is approximately zero for CQRS workload service accounts when HLD §20.6 is applied. A design that sets `gated_raw_bytes` equal to a full-table scan per request (D2) or that enables `DATA_READ` on Cloud SQL (every customer request becomes an audit event) dominates this sum. Those two terms are why D3 and the audit exemption exist.

Measured inputs Phase 0 must collect before anyone quotes a rupee total: CQRS requests/day, fraction that are payments, fraction that open the gate, median bytes of a gated job, log GB/day after exclusions, Neev calls and tokens by tier.

---

## 13. AI agents, tools, MCP, and A2A

### 13.1 Parent and roles

The parent is `cqrs-agent`, called by `cqrs-orchestrator`. It is a bounded loop, not an open planner. Maximum 3 iterations, one wall-clock budget (6 s sync, 30 s async), and a hard stop. It cannot add a tool at runtime. Tool calls go to `cqrs-mcp` and nowhere else. "Deploy alone" in the table means a separate agent. It does not mean a separate tool service. Those services are HLD §9.4.

| Role | Scope | Allowed tools | Prohibited | Evidence required | Timeout | Escalate when | Deploy alone? |
|---|---|---|---|---|---|---|---|
| Functional | Business outcome | `rules.Evaluate`, `knowledge.Search` | Status writes, Neev, raw logs | Rule snapshot id | Inside the parent budget | Confidence under 0.6 after rules | No |
| Technical | Failure after money check | `txnStatus.Get`, `rcaGate.Evaluate`, `safeRca.Get` | Payment commands, Cloud Logging, BigQuery | Status result, then Safe RCA only if the gate ran | Status 400 ms. Safe API 2.5 s | Gate says high severity, or UNKNOWN | No |
| Knowledge | Sanitised snippets | `knowledge.Search` | Unsanitised runbooks | Row has sanitizer version | 150 ms, no retry | Empty is acceptable | The index is a service. The role is not |
| Guidance | Template choice | None that call a model. Explain calls Neev | Inventing a cause, choosing `PAY_AGAIN` | Template approved for locale | 50 ms plus optional 1 s paraphrase | Validator failure | No |
| Ticket | Propose | `ticket.Propose` | Creating the case inline, writing internal RCA into the case | Consent when policy requires it | Async | HITL queue under confidence 0.7 or high impact | The worker is a service. The decision role is not |
| Policy | Allow the next call | OPA | — | — | In-process | Deny stops the tool | Embedded |

### 13.2 MCP and A2A

| Path | Choice | Why |
|---|---|---|
| CRM or SDK to `cqrs-api` | HTTPS | The channel and CRM contracts. Query and command planes stay split |
| AI Banking orchestrator to `cqrs-orchestrator` | A2A, mTLS, release 2 | The bank orchestrator already speaks A2A. CQR implements the server side for one skill |
| Orchestrator to agent | gRPC, mTLS | Same trust domain. The agent does not sit on the public edge |
| Agent to `cqrs-mcp` | MCP Streamable HTTP, mTLS | DD-19. One server, the fixed catalogue from HLD §10.5. Stdio is not used between pods |
| MCP to each tool service | gRPC, mTLS | Typed, no runtime discovery |
| Intent and guidance to Neev | gRPC to `cqrs-model-gateway`, then HTTPS | DD-11. One credential, caps, cache |
| Evidence to Drishti | Drishti Safe API | The sanitiser stays in Drishti. CQR does not wrap Drishti's internal agents |
| Tickets to CRM and ServiceNow | HTTPS | Vendor APIs, outbox |

### 13.3 Abuse and token controls

| Risk | Control |
|---|---|
| Infinite loop | Step cap 3, no tool may call the parent, deadline |
| Excess tool calls | Allow-list, one status call, one safe-RCA call, cache |
| Duplicate investigation | Dedup key and RCA cache. Second call returns the frozen sentence |
| Prompt injection in an error string or a document | Free text is data, length-capped, masked. Model output must match a schema or be discarded. Retrieved text must already be sanitised |
| Cross-customer read | JWT customer hash. Status API ownership check. Cache does not key only on transaction id |
| Hallucinated cause | Grade is assigned before the model runs. Model may paraphrase an approved sentence only |
| Repeated queries | Gate, cache, banner short-circuit |
| Token spend | Tier S cap 256/32, Tier G cap with cached prefix, exact cache, daily INR shed, no timeout retry, load tests use a stub |

Budgets: sync 6 s, async 30 s, Neev 1 s, status 400 ms, safe API 2.5 s. When a budget is exhausted the customer still receives a safe template and a complaint action.

---

## 14. Data contracts

Synthetic values only. Timestamps are UTC.

### 14.1 Transaction outcome event

```json
{
  "event_id": "01JB0K2S7W5X8QZ4R3N6M9P1T2",
  "schema_version": "1.0",
  "event_timestamp": "2026-10-22T09:30:12Z",
  "transaction_id": "TXN-EXAMPLE-0001",
  "journey_id": "JRN-EXAMPLE-0001",
  "correlation_id": "7c1e9a6e-4d1c-4a9f-9a1e-0b6c3f9d2a11",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "customer_hash": "hmac-example",
  "module": "UPI",
  "outcome": "FAILED",
  "error_code": "U30",
  "error_category": "BUSINESS",
  "debited": false
}
```

No account number, no VPA, no amount in the CQRS copy. Amount bands, if a rule needs them, stay in the rules service.

### 14.2 API execution event

```json
{
  "event_id": "01JB0K2S7W5X8QZ4R3N6M9P1T3",
  "schema_version": "1.0",
  "event_timestamp": "2026-10-22T09:30:12Z",
  "correlation_id": "7c1e9a6e-4d1c-4a9f-9a1e-0b6c3f9d2a11",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "service_name": "payments-api",
  "operation_name": "SubmitPayment",
  "dependency_name": "partner-bank",
  "outcome": "TIMEOUT",
  "error_code": "DEP-504",
  "error_category": "INTEGRATION",
  "duration_ms": 2100,
  "evidence_reference": "span:00f067aa0ba902b7"
}
```

`service_name` and `dependency_name` stay in Drishti. The sanitizer replaces them with a safe reason code before anything reaches CQRS.

### 14.3 Structured log (minimum)

```json
{
  "ts": "2026-10-22T09:30:12Z",
  "severity": "ERROR",
  "service": "payments-api",
  "correlation_id": "7c1e9a6e-4d1c-4a9f-9a1e-0b6c3f9d2a11",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "event": "dependency_timeout",
  "duration_ms": 2100
}
```

No body, no Authorization header, no PAN.

### 14.4 RCA evidence and finding (internal)

```json
{
  "evidence_reference": "fp:9b1c0a",
  "correlation_id": "7c1e9a6e-4d1c-4a9f-9a1e-0b6c3f9d2a11",
  "window_start": "2026-10-22T09:28:00Z",
  "window_end": "2026-10-22T09:32:00Z",
  "grade": "CONFIRMED",
  "error_category": "INTEGRATION",
  "safe_reason_code": "PARTNER_BANK_SLOW",
  "bytes_billed": 1048576
}
```

### 14.5 Customer response

```json
{
  "resolutionId": "01JB0K2S7W5X8QZ4R3N6M9P1T2",
  "status": "COMPLETED",
  "category": "KNOWN_TECHNICAL",
  "moneyMovement": "NOT_DEBITED",
  "customerMessage": "The partner bank is taking longer than expected to respond.",
  "nextBestAction": "RETRY_LATER",
  "retry": { "shouldRetry": true, "retryAfterSeconds": 300 },
  "templateId": "T-PB-01",
  "templateVersion": 3,
  "locale": "en-IN"
}
```

For `PENDING_UNKNOWN`, `shouldRetry` is false and `nextBestAction` is `CHECK_STATUS`. The decision trace is not in this payload.

### 14.6 Audit event

```json
{
  "event_id": "01JB0K2S7W5X8QZ4R3N6M9P1T9",
  "schema_version": "1.0",
  "event_timestamp": "2026-10-22T09:30:13Z",
  "actor": "cqrs-resolution",
  "action": "ADVICE_SHOWN",
  "resolution_id": "01JB0K2S7W5X8QZ4R3N6M9P1T2",
  "correlation_id": "7c1e9a6e-4d1c-4a9f-9a1e-0b6c3f9d2a11",
  "template_id": "T-PB-01",
  "template_version": 3,
  "prompt_version": null,
  "model_id": null
}
```

When Neev ran, `prompt_version` and `model_id` are set. Prompt text is not.

### 14.7 Why bodies stay out of the model

A raw payment body can contain account identifiers, beneficiary names and free-text remarks. Those are both a privacy breach and a prompt-injection channel. The model receives a masked utterance or an approved template plus allow-listed variables. Evidence the model is not allowed to see is referenced by id inside Drishti only.

---

## 15. Security and threat model

| Control | Implementation |
|---|---|
| Authentication | Channel JWT, audience `cqrs`, JWKS, device binding |
| Authorisation | `customer_hash = HMAC(sub)`. Every read of a resolution or ticket checks the owner. Employee access checks CRM entitlement, then CQRS checks the case reference |
| BOLA / IDOR | Transaction id, resolution id, and CRM reference in the body or URL are lookup keys, not capabilities. Mismatch is 403. No sequential guessing: ULIDs, and 404 vs 403 does not reveal another customer's data (same response shape) |
| Service identity | Workload Identity per service. Safe API allow-lists one principal |
| Encryption | TLS 1.2+, mTLS in mesh, CMEK on SQL, BigQuery, GCS, Pub/Sub |
| Masking | Gateway, before logs and before Neev |
| Prompt construction | Template and schema. User text wrapped as data. Length cap |
| DLP | Ticket payloads scanned for PAN, phone, card, name, IP |
| Audit | Frozen advice, template version, model id, prompt version, gate decision. Admin Activity always on. Workload DATA_READ off |
| Tool authz | OPA. No raw tool. No payment command tool |
| Human approval | HITL for low-confidence or high-impact tickets. No autonomous reversal in v1 |
| Secrets | Secret Manager CSI. Neev secret only on model-gateway |
| Retention and erasure | HLD §16.1 |
| Model provider | Neev in-region, private endpoint, prompt logging off, no training on CQRS prompts (contract assumption A4, confirm with the Neev owner) |
| Untrusted input | Logs, error strings, documents, and model output are untrusted. Validators run on the way out |

STRIDE summary lives in HLD §15.3. The addition in this document is the explicit BOLA check on the status read and on the contact-centre statement read.

---

## 16. Reliability, SLOs, and disaster recovery

Proposed targets, to be accepted by the business. They are not a guarantee of zero failure.

| SLI | Proposed SLO |
|---|---|
| Query-plane availability, excluding planned maintenance | 99.95 % monthly |
| Command-plane availability | 99.9 % monthly |
| Functional and known-technical P95, status call included | ≤ 2.5 s |
| Path that waits for sanitised RCA, sync P95 | ≤ 6 s |
| Share of payment responses that set `shouldRetry=true` while status was not `NOT_DEBITED` | 0 |
| Leak of a forbidden internal term | 0 |
| Ticket duplicates inside the dedup window | < 2 % |

Customer latency and investigation completion are different clocks. The sync response may be a safe template or a 202. Drishti may finish later inside the 30 s async budget. A miss becomes UNKNOWN, not a hung request.

| Mechanism | Choice |
|---|---|
| Timeouts | LLD §11. Status has no retry |
| Retry | Idempotent reads once. Neev never on timeout. CRM with backoff and jitter, max 5 |
| Breakers | Per dependency, including status, Drishti, Neev, CRM |
| Bulkheads | Status and Neev have their own in-flight caps |
| Backpressure | 429 at the gateway before pods saturate. Banner absorbs outage bursts |
| Queue saturation | Ticket consumers cap outstanding messages. DLQ alerts |
| Cache down | Continue without cache, tighter local rate limit |
| BigQuery down | Projections pause. Hot path does not read BigQuery, so explanations continue. New fingerprints wait |
| Logging query down | Only Drishti is affected. Gate failure degrades to template |
| Neev down | Templates. Paraphrase off |
| Region loss | Fail over to asia-south2. Serve templates and status. Neev only if its DR endpoint is up. Do not block failover on the model |

Partial failure is normal. The degradation ladder is full, then templates, then no RCA, then banner, then kill switch with a complaint link.

---

## 17. Cost model and trade-offs

The full control list is HLD §20. This section records the architectural trade-offs.

| Choice | What it spends | What it avoids |
|---|---|---|
| Status read on every payment question | One indexed OLTP read | A wrong retry, and a log query that cannot answer "did it post" |
| Summary tables every 15 minutes | Steady small scans | Per-question warehouse scans |
| RCA gate | A Redis window | Most BigQuery and Logging queries |
| In-process classifier | A few megabytes of model in the pod | A Neev call on the common path |
| Neev Tier S / Tier G caps and caches | Residual tokens | A generative call per request |
| One log line per request | Small ingestion | A line per hop across 65 services from CQRS itself |
| DATA_READ off for workloads | Almost no audit ingestion from CQRS | An audit event per SQL read at customer QPS |
| Dedup and parent incident | One case per outage | A ticket storm |
| pgvector in Cloud SQL | Simpler ops, embeddings of sanitised chunks only | A second cluster, until measurements say otherwise |
| Standby region at minimum | Idle floor | A full second production, and standby Neev traffic |
| MCP / A2A not adopted | — | Extra hops and a second auth model on the hot path |

No numeric "percent saved" is claimed here beyond the parent HLD's design targets for exclusions and partition pruning, which themselves depend on Drishti applying them. Rupee totals wait on Phase 0 measurements and the contract price card.

---

## 18. Implementation roadmap

Mapped to HLD §24. Each phase is shippable. Later phases do not reopen money safety.

### Phase 1 — Observability foundations (HLD phase 0, part)

| | |
|---|---|
| Deliverables | Correlation and journey id audit, redaction, outcome events for in-scope modules, CQRS reject path when the id is missing |
| Depends on | Channel and backend owners |
| Acceptance | In-scope failures carry correlation id in logs and traces. Sampled bodies contain no PAN |
| Risk | Legacy modules cannot propagate. They stay outside the CQRS flag |

### Phase 2 — Evidence retrieval (HLD phase 0–2)

| | |
|---|---|
| Deliverables | Summary tables, correlation index, projection jobs with byte caps, Drishti safe API stub then live |
| Depends on | Phase 1 ids |
| Acceptance | A gated lookup dry-runs under the byte cap. A missing id does not scan the table |
| Risk | Summary lag hides a brand-new incident. Mitigate with the banner path and UNKNOWN, not with a full scan |

### Phase 3 — Deterministic RCA and payment safety (HLD phase 1–2)

| | |
|---|---|
| Deliverables | Catalogue, rules, gate, status client, freeze trigger, complaint clock |
| Depends on | Status API contract |
| Acceptance | Pending, unknown, and status-down never set `shouldRetry`. Success-after-UI-error returns success. 0 forbidden-term leaks |
| Risk | Status API semantics for deemed UPI differ by scheme. The unknown bucket must be the safe bucket |

### Phase 4 — Explanation (HLD phase 1)

| | |
|---|---|
| Deliverables | Templates in en-IN and hi-IN for enabled modules, composer, Neev stub then Tier S for low-confidence free text. Paraphrase flag off |
| Depends on | Phase 3 grades |
| Acceptance | Neev not called on catalogue hits. Load test dials the stub only. Tokens/call within 15 % of the approved prompt |
| Risk | A prompt change inflates tokens. Release gate compares the golden set |

### Phase 5 — Operations (HLD phase 2–3)

| | |
|---|---|
| Deliverables | CRM and ServiceNow, HITL, contact-centre statement read, feedback, learning proposals |
| Depends on | Vendor idempotency |
| Acceptance | Dedup under 2 %. Complaint timestamp stable across retries. Agent API returns no service names |
| Risk | Ticket storm. Banner and parent incident are the mitigation, tested before full rollout |

### Phase 6 — Scale (HLD phase 3)

| | |
|---|---|
| Deliverables | Budgets live, DR drill, canary by module, cost reconciliation |
| Depends on | Measured volumes |
| Acceptance | SLOs at the agreed load. Data-access GB under the ceiling. Neev drift under 5 % |
| Risk | The 5 % design point is low or high. Ceilings move. The ladder does not |

---

## 19. Testing and acceptance

| Area | Proof |
|---|---|
| BOLA | A resolution, ticket, statement, and transaction id of customer A, presented with customer B's JWT, is denied. A body field `customerId` does not override the JWT |
| Payment matrix | SUCCESS, NOT_DEBITED, REVERSED, PENDING, DEEMED, timeout. Only NOT_DEBITED may retry |
| Gate | Table tests for C1–C7 and F1–F7 |
| Sanitizer | Fixture corpus. Internal strings never appear in the customer payload or the CRM summary |
| Freeze | Update of `customer_message` raises the trigger exception |
| Complaint clock | Two complaints in the dedup window share `complaint_opened_at` |
| Neev | Stub in k6. Timeout does not retry. Budget shed returns the template |
| Retrieval | Job without a partition predicate fails CI. Dry run over cap is not submitted |
| Injection | Error text and document text that say "ignore instructions" do not change the tool plan or the grade |
| Load | Query plane at the agreed burst with the Neev stub and with the banner path skipping status |
| DR | Failover drill, RPO/RPO measured, recorded against the proposed targets |
| Locale | Missing hi-IN template falls back to approved en-IN. A module flag cannot enable a locale with a gap |

LLD §16 is the execution plan for these tests.

---

## 20. Decisions, alternatives, and open questions

### 20.1 Decisions

| ID | Decision |
|---|---|
| E1 | Customer plane and Drishti plane do not share data stores or credentials |
| E2 | Retrieval design D3. D1 and D2 are not the customer path |
| E3 | One MCP server between `cqrs-agent` and the tool services. A2A only from the AI Banking orchestrator to `cqrs-orchestrator`, in release 2. The tool list is fixed |
| E4 | Payment status is read from the domain API before any RCA or retry sentence |
| E5 | The model cannot assign a cause grade, a retry flag, or a deep link |
| E6 | CQRS is not imposed on core banking or payment posting |
| E7 | Vector search does not answer "what happened to this transaction" |
| E8 | Contact centre v1 sees the frozen sentence only. An agent copilot is roadmap |
| E9 | Internal engineering RCA stays in Drishti, including service names |
| E10 | Cost ceilings ship closed (Neev daily INR at 0 until FinOps sets them, DATA_READ off) |

### 20.2 Alternatives rejected

| Alternative | Why not |
|---|---|
| One public agent with tools for logs, SQL, and reversals | Breaks the trust boundary and the "do not pay again" rule |
| A microservice per poster box, wired to each other with A2A | Loops and a second orchestrator. CQR's own split is the HLD §9.4 list, and only the bank orchestrator uses A2A |
| One MCP server per tool, or tools discovered at runtime | Breaks DD-06. There is one `cqrs-mcp` and the catalogue in HLD §10.5 |
| Event-sourced core banking as a prerequisite | Not required to explain failures, and it is a multi-year programme of its own |
| Customer-plane BigQuery | Puts the warehouse on the P95 and the raw logs next to the model |
| Always-on RCA | Cost and latency. The gate exists because of this |
| Rewriting the frozen sentence after a better RCA | Breaks the dispute record |

### 20.3 Open questions

| # | Question | Owner |
|---|---|---|
| 1 | Confirm deemed/pending enum values per scheme on the status API | Payments |
| 2 | Set `GRIEVANCE_TAT` | Compliance |
| 3 | Confirm Neev context-cache pricing, prompt-logging switch, and no-training clause | AI platform, FinOps, Security |
| 4 | Measure the 2–5 % request band and gated bytes | CQRS, Drishti |
| 5 | Languages beyond English and Hindi for v1 | Product |
| 6 | Whether any internal team needs MCP inside Drishti. Default remains no for CQRS | Drishti |

### 20.4 Single points and complexity

| Item | Note |
|---|---|
| Transaction-status API | Customer payment advice depends on it. Failure mode is safe (no retry) but useless if the API is down for long. The payment domain's availability becomes part of this SLO |
| drishti-safe-api | Only path for richer causes. Degrades to templates. Not a single point for the functional path |
| model-gateway | Single Neev identity, by design. Templates cover its outage |
| Cloud SQL | HA and a regional replica. CQRS product state, not the ledger |
| Operational complexity | Two planes, a gate, and a sanitizer are the cost of keeping raw diagnostics away from customers. Collapsing them would be simpler and unsafe |

---

## Appendix — How this document maps to the parent HLD

| This document | Parent |
|---|---|
| Planes, gate, sanitizer, Neev caps | HLD DD-01, DD-05, DD-11, DD-15, DD-16, §10, §12, §20 |
| Payment status and frozen sentence | HLD DD-17, DD-18, §11.7, §11.8 |
| Service behaviour, DDL, algorithms | `CQRS-LLD.md` |
| 10-stage poster | `CQRS-Resolution-Flow.md` |
