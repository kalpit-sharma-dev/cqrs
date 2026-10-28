# CQRS Resolution Flow

**From Customer Issue to Instant Resolution or Ticket Creation**

AI-Powered | Customer-Centric | Secure | Scalable — 5.5 Crore Customers | 1.5 Crore Daily Logins

Companion diagram to HLD v1.3 and LLD v1.3. Stages 1–7 and 10 are the resolution path. Stage 8 is the data layer. Stage 9 is ticketing, taken only when DD-09 says so.

## How this flow is deployed

The stages below are the behaviour. HLD §9.4 is the process that runs each stage. The agent does not call a stage in-process. It calls `cqrs-mcp`, and MCP calls the owner.

| Stage | Deployable |
|---|---|
| 1 Channel | Release 1: CRM. Release 2: MB/NB SDK and the custom UI |
| 2 API Gateway | `cqrs-api`. Bank edge keeps device risk and bot scoring |
| 3 Intent | `cqrs-intent` and `cqrs-context`, after `cqrs-orchestrator` opens the case |
| 4 Safe RCA | `cqrs-decision` evaluates C1–C7 / F1–F7. `cqrs-evidence` calls Drishti only when the gate returns run. FPN selects MB or NB |
| 5 Resolution engine | `cqrs-agent` plans. `cqrs-decision` decides |
| 6 Functional or technical | `cqrs-intent` and `cqrs-decision` |
| 7 Known or unknown | `cqrs-knowledge` |
| 8 Data sources | Drishti for raw logs. `cqrs-projections` for summary tables. `cqrs-health` reads Redis |
| 9 Ticketing | `cqrs-tickets` |
| 10 Customer-safe output | `cqrs-guidance`. Neev, when used, is `cqrs-model-gateway` only |

`cqrs-agent` to `cqrs-mcp` is MCP over mTLS. Every other internal hop is gRPC over mTLS. Release 2 adds A2A from the AI Banking orchestrator to `cqrs-orchestrator`.

## End-to-end flow

```mermaid
flowchart LR
    %% ───────────────── 1. Channel ─────────────────
    subgraph S1["1. Mobile Banking App / Net Banking"]
        direction TB
        C1["Customer initiates a query<br/>or arrives due to a failure"]
        C1a["Transaction Failure"]
        C1b["Service Error"]
        C1c["Feature Not Working"]
        C1d["General Query"]
        C1e["Raise a Complaint"]
        C1 --> C1a & C1b & C1c & C1d & C1e
    end

    %% ───────────────── 2. Gateway ─────────────────
    subgraph S2["2. CQRS API Gateway — Secure & Scalable Entry Point"]
        direction TB
        G1["Authentication<br/>(mTLS / OAuth)"]
        G2["Rate Limiting<br/>& Throttling"]
        G3["Fraud Checks"]
        G4["Request Validation<br/>& Enrichment"]
        G5["Route to CQRS Services"]
        G1 --> G2 --> G3 --> G4 --> G5
    end

    %% ───────────────── 3. Intent ─────────────────
    subgraph S3["3. Intent Detection Engine — Understand the Customer Issue"]
        direction TB
        I1["NLP & Text Analysis<br/>(LLM + Rules)"]
        I2["Classify Module<br/>(UPI, NEFT, Cards, Login, etc.)"]
        I3["Identify Issue Type<br/>(Functional / Technical)"]
        I4["Extract Context<br/>(Error code, txn ID, device info)"]
        I5["Look up Customer Profile<br/>& History"]
        I1 --> I2 --> I3 --> I4 --> I5
    end

    %% ───────────────── 4. Safe RCA ─────────────────
    subgraph S4["4. Safe RCA Fetch — Get Insights (Sanitized)"]
        direction TB
        R1["Query Optimized Log Summaries<br/>(BigQuery)"]
        R2["Fetch Error Patterns<br/>(Vector DB)"]
        R3["Search Runbooks<br/>(Knowledge Base)"]
        R4["Check Service Health<br/>(Kubernetes / Metrics)"]
        R5["Get Sanitized RCA<br/>(from internal engines)"]
        R1 --> R2 --> R3 --> R4 --> R5
    end

    %% ───────────────── 5. Resolution ─────────────────
    subgraph S5["5. Resolution Engine — Analyze & Decide"]
        direction TB
        E1["Apply Business Rules<br/>(limits, cool-down, memos)"]
        E2["RCA Analysis<br/>(LLM + Rules + ML)"]
        E3["Determine Next Best Action"]
        E4["Prepare Customer Explanation"]
        E5["Decide if Ticket is Required"]
        E1 --> E2 --> E3 --> E4 --> E5
    end

    %% ───────────────── 6 / 7. Decisions ─────────────────
    subgraph S6["6. Functional or Technical? — Decision"]
        D1{"Is it a<br/>Functional Issue?"}
        TECH["Technical Issue<br/>(Go to error check)"]
    end

    subgraph S7["7. Error Classification — Known or Unknown?"]
        D2{"Is it a Known<br/>Error Pattern?"}
        KNOWN["Use Known Resolution"]
        UNKNOWN["Unknown Error<br/>(Requires Deeper RCA<br/>and Possible Ticket)"]
    end

    GUIDE["Show predefined guidance<br/>Next steps / retry advice<br/>Estimated resolution time (if any)<br/>No ticket required"]

    %% ───────────────── 8. Data sources ─────────────────
    subgraph S8["8. Supporting Data Sources (Optimized Access)"]
        direction LR
        BQ[("BigQuery<br/>(Transaction Logs)<br/>• Partitioned tables<br/>• Clustered by error code & correlation ID<br/>• Pre-aggregated summaries<br/>• Query only required fields")]
        CL[("Cloud Logging<br/>(Application & Nginx Logs)<br/>• Log exclusions (drop noisy logs)<br/>• Filtered log sinks<br/>• Retention policies<br/>• Access via summary tables (avoid full scans)")]
        K8S[("Kubernetes (GKE)<br/>Workload Health<br/>• Pod status<br/>• CrashLoopBackOff<br/>• Deployment events<br/>• Scaling metrics<br/>• Service health")]
        KB[("Knowledge Base<br/>& Runbooks<br/>• Service runbooks<br/>• Error resolution guides<br/>• Business functionality<br/>• Known error mappings<br/>• LLM + Vector Search")]
    end

    %% ───────────────── 9. Ticketing ─────────────────
    subgraph S9["9. Ticketing Systems (if required)"]
        direction LR
        CRM["CRM (Customer Management)<br/>• Create customer ticket<br/>• Update ticket status<br/>• Link with transaction ID<br/>• Customer notifications<br/>• Capture customer consent"]
        SNOW["ServiceNow (IT Service Management)<br/>• Create incident<br/>• Assign to support teams<br/>• Track technical resolution<br/>• Sync status with CRM<br/>• Update customer"]
        CRM <--> SNOW
    end

    %% ───────────────── 10. Output ─────────────────
    subgraph S10["10. Customer-Safe Output — Response to Customer (MB/NB App)"]
        OUT["Clear, simple explanation<br/>Next steps / retry guidance<br/>Ticket reference (if created)<br/>Estimated resolution time<br/>Better customer experience"]
    end

    %% ───────────────── Main path ─────────────────
    S1 --> S2 --> S3 --> S4 --> S5 --> D1

    D1 -- Yes --> D2
    D1 -- No --> TECH
    TECH --> D2
    D2 -- Yes --> KNOWN
    D2 -- No --> UNKNOWN
    KNOWN --> GUIDE
    GUIDE --> OUT
    UNKNOWN --> S9
    S9 -- "Triggered automatically for unknown/technical<br/>issues with sanitized RCA details" --> OUT

    %% ───────────────── Data source feeds ─────────────────
    S8 -. optimized access .-> S3
    S8 -. optimized access .-> S4
    S8 -. optimized access .-> S5

    %% ───────────────── Styling ─────────────────
    classDef stage fill:#eaf2fb,stroke:#1a4e8a,color:#0b2545
    classDef decision fill:#fff7e0,stroke:#c98a00,color:#3a2a00
    classDef good fill:#e6f6e6,stroke:#2e8b57,color:#0f3d1f
    classDef bad fill:#fdecec,stroke:#c0392b,color:#4a0f0f
    classDef data fill:#f4f4f4,stroke:#555,color:#222
    classDef ticket fill:#e8eefc,stroke:#3b5bdb,color:#1b2a66

    class C1,C1a,C1b,C1c,C1d,C1e,G1,G2,G3,G4,G5,I1,I2,I3,I4,I5,R1,R2,R3,R4,R5,E1,E2,E3,E4,E5 stage
    class D1,D2 decision
    class KNOWN,GUIDE,OUT good
    class TECH,UNKNOWN bad
    class BQ,CL,K8S,KB data
    class CRM,SNOW ticket
```

## Key cost optimization strategies

```mermaid
flowchart LR
    subgraph COST["Key Cost Optimization Strategies"]
        direction LR
        X1["Log Exclusions<br/>Reduce ingestion cost by 40–60%"]
        X2["Partitioning & Clustering<br/>Reduce query cost by 80–95%"]
        X3["Pre-aggregated Tables<br/>Query summaries, not raw logs"]
        X4["On-demand RCA<br/>Only for technical / unknown errors"]
        X5["Retention & Archival<br/>Hot: 30 days — Archive: 90+ days"]
        X6["Sampling & Caching<br/>Avoid repeated queries"]
        X7["Neev AI token ladder<br/>Deterministic first · Tier S · cache · daily budget"]
        X8["Data Access audit logs<br/>Workload DATA_READ off · one human sink"]
    end

    classDef cost fill:#eaf2fb,stroke:#1a4e8a,color:#0b2545
    class X1,X2,X3,X4,X5,X6,X7,X8 cost
```

## Stage summary

| # | Stage | Purpose | Outcome |
|---|---|---|---|
| 1 | Mobile Banking App / Net Banking | Customer initiates a query or arrives due to a failure (transaction failure, service error, feature not working, general query, complaint) | Request enters the platform |
| 2 | CQRS API Gateway | Authentication (mTLS / OAuth), rate limiting & throttling, fraud checks, request validation & enrichment, routing | Validated, secured request routed to CQRS services |
| 3 | Intent Detection Engine | NLP & text analysis (LLM + rules), module classification, issue type, context extraction, customer profile & history | Classified intent plus context for RCA |
| 4 | Safe RCA Fetch | Optimized log summaries (BigQuery), error patterns (Vector DB), runbooks, service health (Kubernetes / metrics), sanitized RCA | Customer-friendly RCA insights without exposing internal details |
| 5 | Resolution Engine | Business rules, RCA analysis (LLM + rules + ML), next best action, customer explanation, ticket decision | Resolution path |
| 6 | Functional or Technical? | Decide whether the issue is functional or technical | Functional → error classification; Technical → error check |
| 7 | Error Classification | Decide whether the error is a known pattern | Known → predefined guidance, no ticket; Unknown → deeper RCA and possible ticket |
| 8 | Supporting Data Sources | BigQuery, Cloud Logging, Kubernetes (GKE), Knowledge Base & Runbooks with optimized access patterns | Low-cost evidence for stages 3–5 |
| 9 | Ticketing Systems | CRM (customer management) and ServiceNow (IT service management), kept in sync | Ticket / incident created for unknown or technical issues |
| 10 | Customer-Safe Output | Clear explanation, next steps / retry guidance, ticket reference, estimated resolution time | Better customer experience |

## Production cost controls (Neev, logs, data-access audit)

The poster strategies above cover log ingestion and query bytes. At 1.5 crore daily logins two further lines dominate if they are left open, and both are specified in HLD §20 and LLD §4.15 / §10.7:

| Line | Control |
|---|---|
| Neev AI Models API (input, output, cached-prefix and embedding tokens) | Catalogue, rules, fingerprint and an in-process classifier run first. Neev is a fallback: Tier S classify capped at 256/32 tokens, optional Tier G paraphrase behind a flag, embeddings in batch only. Exact and semantic caches. Daily INR budget sheds to templates. Prompt and completion text are not logged. Load tests use a stub |
| Application logging | One gateway summary line per request; downstream WARN/ERROR only; health checks excluded; Envoy 2xx sampled at 1 % |
| Cloud Audit Data Access logs | `DATA_READ` disabled for CQRS workload service accounts (Cloud SQL, BigQuery, Secret Manager, KMS, Neev). Admin Activity stays on. One human/break-glass sink, not a copy in BigQuery |
