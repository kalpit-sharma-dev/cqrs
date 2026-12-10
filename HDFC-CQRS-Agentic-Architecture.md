# HDFC Bank — AI Powered Customer Issue Resolution Platform

Mermaid rendering of the reference poster: **Agentic Architecture with CQRS, GCP, NEEV AI, banking grade** (5.5+ crore customers).

The poster is one canvas. It is drawn here as separate views so each layer stays readable: system context, the CQRS agent, NEEV, the data stores, core systems, then security and GCP. Every box on the poster is in one of these views. Nothing on the poster is renamed.

The CQRS Agent box is implemented as the seventeen phase-1 workloads in HLD §9.4: `cqrs-api`, `cqrs-orchestrator`, `cqrs-agent`, one MCP server, and the tool services. The Entry Gateway and the Agent Orchestrator on this poster stay bank platforms. Release 2 calls CQR from that orchestrator over A2A. CQR does not call the FD, RD, deposits, fund transfer, or statement agents.

| Arrow | Meaning |
|---|---|
| Solid | Synchronous request / response |
| Thick | Agent-to-agent (A2A) over mTLS |
| Dotted | Asynchronous notification, cache read, or feedback |

## 1. System context

Customer channels enter only through the Entry Gateway Service. The Agent Orchestrator is the only A2A router. Existing domain agents stay independent. The CQRS agent is the customer-issue path; the other agents are FD, RD, Deposits, Fund Transfer, and Statement.

```mermaid
flowchart LR
  subgraph CH["Customer Channels"]
    direction TB
    MB["Mobile Banking App"]
    NB2["NetBanking"]
    CUST["Customer"]
  end

  EGS["API Gateway / Entry Gateway Service<br/>Authentication, OAuth 2.0<br/>Rate limiting and bot protection<br/>Device risk and fraud checks"]
  AOS["Agent Orchestrator<br/>A2A protocol, agent to agent<br/>Route to the right agent<br/>SLA, retry, circuit breaker"]

  subgraph DOM["Other domain agents, existing"]
    direction TB
    FD["FD Agent"]
    RD["RD Agent"]
    DEP["Deposits Agent"]
    FT["Fund Transfer Agent"]
    ST["Statement Agent"]
    CQ["CQRS Agent"]
  end

  CUST --> MB
  CUST --> NB2
  MB -->|"HTTPS TLS 1.3"| EGS
  NB2 -->|"HTTPS TLS 1.3"| EGS
  EGS ==>|"A2A mTLS"| AOS
  AOS ==>|"A2A mTLS"| FD
  AOS ==>|"A2A mTLS"| RD
  AOS ==>|"A2A mTLS"| DEP
  AOS ==>|"A2A mTLS"| FT
  AOS ==>|"A2A mTLS"| ST
  AOS ==>|"A2A mTLS"| CQ

  classDef channel fill:#e8f1fb,stroke:#1a4e8a,color:#0b2545
  classDef edge fill:#d6e6f8,stroke:#1a4e8a,color:#0b2545
  classDef orch fill:#1a4e8a,stroke:#0b2545,color:#ffffff
  classDef agent fill:#eef6ff,stroke:#1a4e8a,color:#0b2545
  class MB,NB2,CUST channel
  class EGS edge
  class AOS orch
  class FD,RD,DEP,FT,ST,CQ agent
```

## 2. CQRS agent — customer issue resolution

This is the centre of the poster. Stage 1 is a parallel fan-out: the poster budgets that read model at under 800 ms, so the seven services do not wait on each other. They join at the Resolution Decision Engine. Stage 2 is the write model. Stage 3 is the customer response. Ticket creation still produces a customer message.

```mermaid
flowchart TB
  INP["Input from customer<br/>Issue description, voice or text<br/>Transaction details · screenshot or error code<br/>Customer ID · device and app version · channel"]

  subgraph READ["1. Read model — understanding and analysis, RCA pipeline<br/>Parallel processing, optimized for under 800 ms"]
    direction LR
    IC["Intent Classification Service<br/>Classify intent with NEEV LLM<br/>Feature issue · general query<br/>Transaction failure · service error"]
    NLP["NLP and Text Analytics Service<br/>Summarize query<br/>Extract CID, txn ID, product<br/>Generate embeddings, NEEV"]
    ITC["Issue Type Classifier Service<br/>Map to system category<br/>Rule-based classification<br/>Business taxonomy"]
    CTX["Context Builder Service<br/>Fetch customer profile<br/>Account and transaction history<br/>CRM data enrichment<br/>Build context object"]
    LOG["Log Summarization RCA Engine<br/>Query GCP BigQuery logs<br/>Summarize using NEEV<br/>Detect error patterns<br/>Code-level RCA · search runbooks"]
    HC["Service Health Check Service<br/>Check downstream system health<br/>Finacle, UPI, Card Switch, middlewares<br/>Cached health status, Redis"]
    KEP["Known Error Pattern Engine<br/>Vector search, PGVector<br/>Match with known issues<br/>Return similar resolutions<br/>Confidence scoring"]
  end

  subgraph WRITE["2. Resolution decision — apply business rules, write model"]
    direction LR
    DEC["Resolution Decision Engine<br/>Apply business rules: LM, RLM, Risk<br/>Determine resolution type<br/>Immediate guidance, ticket, escalation, or no action<br/>Confidence threshold"]
    TIX["Ticketing Integration Service<br/>Create CRM / ITSM ticket<br/>SIT, UAT, PROD abstraction<br/>Idempotency and retry<br/>Track ticket status"]
  end

  subgraph OUTP["3. Customer output — response to customer"]
    direction LR
    GEN["Customer Output Generation Service<br/>Customer-friendly response using NEEV<br/>Personalized resolution message<br/>Next steps and ticket details, if any<br/>Multi-language support"]
    RESP["Response to customer<br/>In-app message · SMS · email<br/>Ticket reference · self-help links"]
    CB["Callback and Notification Service<br/>Async updates · push notifications<br/>SMS and email templates<br/>Ticket status updates"]
    FB["Customer Feedback and Learning<br/>Capture feedback<br/>Update knowledge base<br/>Continuous improvement"]
  end

  INP --> IC
  INP --> NLP
  INP --> ITC
  INP --> CTX
  INP --> LOG
  INP --> HC
  INP --> KEP
  IC --> DEC
  NLP --> DEC
  ITC --> DEC
  CTX --> DEC
  LOG --> DEC
  HC --> DEC
  KEP --> DEC
  DEC -->|"guidance or no action"| GEN
  DEC -->|"ticket or escalation"| TIX
  TIX -->|"ticket reference"| GEN
  GEN --> RESP
  TIX -.->|"async status"| CB
  RESP -.->|"feedback"| FB

  classDef input fill:#eef6ff,stroke:#1a4e8a,color:#0b2545
  classDef read fill:#e5f6ea,stroke:#1e7a46,color:#0f3d24
  classDef decide fill:#fff4e5,stroke:#c47b00,color:#3a2a00
  classDef ticket fill:#fdecec,stroke:#b0413e,color:#4a1210
  classDef output fill:#e7f2fb,stroke:#2b6cb0,color:#0b2545
  class INP input
  class IC,NLP,ITC,CTX,LOG,HC,KEP read
  class DEC decide
  class TIX ticket
  class GEN,RESP,CB,FB output
```

## 3. NEEV, data stores, and core systems

NEEV is the only model platform. BigQuery is the log store for RCA. Postgres with PGVector is the operational store and the vector index. Redis is the cache that makes the 800 ms read model possible. Core banking remains the system of record: the agent reads health and customer context, and it creates a CRM ticket. It does not post a payment.

```mermaid
flowchart LR
  subgraph AI["Who calls NEEV"]
    direction TB
    IC2["Intent Classification<br/>classify intent"]
    NLP2["NLP and Text Analytics<br/>generate embeddings"]
    LOG2["Log Summarization RCA<br/>summarize logs"]
    GEN2["Customer Output Generation<br/>customer wording"]
    KB["Knowledge Base Ingestion<br/>embed runbooks and SOPs"]
  end

  NEEV["NEEV AI Model Services<br/>Internal HDFC AI<br/>Chat Completion API<br/>Embedding API<br/>Model governance · cost management<br/>Responsible AI filters"]

  IC2 --> NEEV
  NLP2 --> NEEV
  LOG2 --> NEEV
  GEN2 --> NEEV
  KB --> NEEV

  classDef caller fill:#e5f6ea,stroke:#1e7a46,color:#0f3d24
  classDef data fill:#efe9fb,stroke:#5b3a8c,color:#2a1848
  class IC2,NLP2,LOG2,GEN2,KB caller
  class NEEV data
```

```mermaid
flowchart LR
  subgraph STORES["Data stores"]
    direction TB
    BQ["Google BigQuery<br/>Logs and audit data<br/>Application logs · transaction logs<br/>Error logs, partitioned<br/>Optimized queries"]
    PG[("Postgres + PGVector<br/>Operational DB and vector store<br/>Customer issue history<br/>Known error patterns<br/>Runbook embeddings · HNSW")]
    RED[("Redis Memorystore<br/>Service health cache<br/>Frequent query cache<br/>Known error cache<br/>Session and context cache")]
  end

  LOG3["Log Summarization RCA"] -->|"bounded log query"| BQ
  KEP3["Known Error Pattern Engine"] -->|"vector search"| PG
  KB3["Knowledge ingestion"] -->|"store embeddings"| PG
  FB3["Feedback and Learning"] -.->|"update knowledge base"| KB3
  HC3["Service Health Check"] -->|"cached health"| RED
  CTX3["Context Builder"] -->|"session and context"| RED

  classDef caller fill:#e5f6ea,stroke:#1e7a46,color:#0f3d24
  classDef data fill:#efe9fb,stroke:#5b3a8c,color:#2a1848
  class LOG3,KEP3,KB3,FB3,HC3,CTX3 caller
  class BQ,PG,RED data
```

```mermaid
flowchart LR
  subgraph CALL["CQRS reads and the ticket write"]
    direction TB
    HC4["Service Health Check<br/>Finacle, UPI, Card Switch, middlewares"]
    CTX4["Context Builder<br/>account and transaction history"]
    TIX4["Ticketing Integration<br/>CRM / ITSM ticket"]
  end

  subgraph CORE["Core banking and external systems"]
    direction TB
    FIN["Finacle / Core Banking"]
    UPI["UPI Switch"]
    CARD["Card Management"]
    TGW["Transaction Gateway"]
    OTH["Other internal systems"]
    CRM["CRM System"]
  end

  HC4 -->|"health"| FIN
  HC4 -->|"health"| UPI
  HC4 -->|"health"| CARD
  HC4 -->|"health"| TGW
  HC4 -->|"health"| OTH
  CTX4 -->|"profile and history"| FIN
  TIX4 -->|"create ticket"| CRM

  classDef caller fill:#e5f6ea,stroke:#1e7a46,color:#0f3d24
  classDef core fill:#fff8e8,stroke:#a37b12,color:#3a2e08
  class HC4,CTX4,TIX4 caller
  class FIN,UPI,CARD,TGW,OTH,CRM core
```

## 4. Security and GCP platform

Security controls and the GCP platform apply to every hop above. They are not a step in the customer flow.

```mermaid
flowchart LR
  subgraph SEC["Security and IAM — zero trust, applies to every hop"]
    direction TB
    IAM["Identity and Access Management"]
    SA["Service Accounts"]
    MESH["mTLS for service mesh"]
    SM["Secret Manager"]
    VPC["VPC Service Controls"]
    ARM["API Security, Cloud Armor"]
    AUD["Audit and Compliance"]
  end

  subgraph GCP["GCP infrastructure, deployment layer"]
    direction TB
    GKE["GKE Autopilot<br/>33 microservices"]
    GLB["Cloud Load Balancing<br/>global"]
    WAF["Cloud Armor<br/>WAF"]
    CSQL["Cloud SQL<br/>Postgres"]
    MSTORE["Memorystore<br/>Redis"]
    ISTIO["VPC / service mesh<br/>Istio, mTLS"]
    CLOG["Cloud Logging and Trace"]
    CMON["Cloud Monitoring<br/>Operations Suite"]
  end

  SEC --- GCP

  classDef sec fill:#f3e8ff,stroke:#6b3fa0,color:#2a1848
  classDef gcp fill:#f4f6f8,stroke:#4a5568,color:#1a202c
  class IAM,SA,MESH,SM,VPC,ARM,AUD sec
  class GKE,GLB,WAF,CSQL,MSTORE,ISTIO,CLOG,CMON gcp
```

## What each view is for

1. **Context.** Mobile Banking and NetBanking call the Entry Gateway over HTTPS TLS 1.3. The gateway authenticates with OAuth 2.0, rate-limits, and checks device risk before the Agent Orchestrator routes over A2A mTLS.
2. **CQRS agent.** Parallel read model, then one decision, then customer output. A ticket is a write. The customer still receives an in-app message, SMS, email, ticket reference, or self-help link. Status updates after that are asynchronous.
3. **NEEV, stores, and core.** Classification, embeddings, log summary, and customer wording go to NEEV. RCA reads BigQuery. Known errors and runbooks use PGVector. Health and session context use Redis. Finacle, UPI, the card switch, the transaction gateway, and CRM stay systems of record.
4. **Platform.** IAM, mTLS, Secret Manager, VPC Service Controls, Cloud Armor, and audit wrap every hop. GKE Autopilot runs the 33 microservices.

Targets printed on the poster, not re-measured here: read-model stage under 800 ms, multi-zone, auto-healing, 99.95% SLA.
