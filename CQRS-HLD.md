# CQRS — Customer Query Resolution System
# High-Level Design (HLD)

**AI-powered, customer-facing autonomous troubleshooting for Mobile Banking (MB) and Internet Banking (NB)**

| Field | Value |
|---|---|
| Document | CQRS High-Level Design (HLD) |
| Version | 1.0 |
| Status | Draft for architecture review |
| Date | 22 October 2026 |
| Classification | Internal |
| Product | CQRS — Customer Query Resolution System ("Ask CQR" in MB/NB) |
| Channels in scope | Mobile Banking app (React Native), Internet Banking (React) — logged-in users (LI). Non-logged-in (NLI) journey is future scope. |
| Scale baseline | 5.5 crore customers, 1.5 crore daily logins, 65+ backend microservices (MB + NB + Common Services) |
| Platform | GCP (GKE, BigQuery, Cloud Logging, Pub/Sub, Memorystore Redis, Cloud SQL PostgreSQL + pgvector, Vertex AI), CRM, ServiceNow, Drishti AI (internal observability platform) |
| Companion documents | `CQRS-LLD.md` (Low-Level Design), `CQRS-Resolution-Flow.md` (resolution flow diagram), `Autonomous-Banking-AI-Agent-BRD-PRD-HLD-LLD-Blueprint.md` (TJSA parent blueprint v2.4), `TJSA-Golang-Implementation-Plan.md` |
| Audience | CTO, Head of Mobile Banking, Head of Internet Banking, Enterprise Architecture, AI/ML Architecture, Cyber Security, Risk & Compliance, Production Engineering / SRE (Drishti), Contact Center / CRM, Service Management (ServiceNow), Product Management |

> **Statement labelling.** As in the parent blueprint, every material statement is a **FACT** (from inputs or the estate), a **DESIGN DECISION** (binding unless overturned by governance), an **ASSUMPTION** (must be validated), a **RECOMMENDATION**, or an **OPTION**.

> **Regulatory note.** This is a solution-design specification, not legal advice. Compliance, Legal, InfoSec, Risk and the DPO must map the referenced controls to current directions before production use.

---

## 0. Document control

### 0.1 Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | 22 Oct 2026 | Architecture | First consolidated draft from the CQRS AI Agent draft, Drishti→CQRS safe-pipeline notes, RCA trigger logic, resolution-flow cases, poster slides and proposal deck |
| 1.0 | 22 Oct 2026 | Architecture | Review-ready HLD; aligned with TJSA blueprint v2.4 conventions (Go platform, CQRS Query/Command planes, GCP estate) |

### 0.2 Approvals (to be completed)

| Role | Name | Decision | Date |
|---|---|---|---|
| Enterprise Architecture | | | |
| Head of Mobile Banking | | | |
| Head of Internet Banking | | | |
| CISO / Cyber Security | | | |
| Risk & Compliance / DPO | | | |
| Production Engineering (Drishti owner) | | | |
| Service Management (CRM / ServiceNow owners) | | | |

### 0.3 Confluence page tree (recommended)

This file is written so each `##` heading can become one Confluence child page.

```
CQRS — Customer Query Resolution System (space home)
├── 01 HLD — Overview, scope, principles            (HLD §1–§7)
├── 02 HLD — System context & logical architecture  (HLD §8–§9)
├── 03 HLD — Component design                        (HLD §10)
├── 04 HLD — End-to-end flows                        (HLD §11–§12)
├── 05 HLD — Data architecture & log optimisation    (HLD §13)
├── 06 HLD — Integration architecture                (HLD §14)
├── 07 HLD — Security, privacy & compliance          (HLD §15–§16)
├── 08 HLD — NFRs, resilience, DR                    (HLD §17)
├── 09 HLD — Observability, deployment, cost         (HLD §18–§20)
├── 10 HLD — AI governance, risks, roadmap           (HLD §21–§25)
├── 11 LLD — Services, packages, interfaces          (LLD §1–§4)
├── 12 LLD — API contracts                           (LLD §5)
├── 13 LLD — Data model, events                      (LLD §6–§7)
├── 14 LLD — Sequences, state machines, algorithms   (LLD §8–§10)
├── 15 LLD — Reliability, security, config           (LLD §11–§13)
└── 16 LLD — Observability, deployment, testing, runbooks (LLD §14–§17)
```

**Importing into Confluence.** Confluence Cloud accepts Markdown paste/import (headings, tables, code blocks are preserved). Mermaid blocks render with a Mermaid macro app (for example "Mermaid Diagrams for Confluence"); where a macro is not available, export each diagram to SVG/PNG with `npx @mermaid-js/mermaid-cli -i diagram.mmd -o diagram.svg` and attach it. All diagrams in this document were validated with `mermaid-cli`.

---

## 1. Executive summary

CQRS (Customer Query Resolution System) is a **customer-facing autonomous troubleshooting agent embedded in Mobile Banking and Internet Banking**. When a payment, login, transfer or feature fails — or when the customer taps **Ask CQR / Get Help** — CQRS:

1. **Detects and classifies** the issue (functional / business error vs technical failure vs unknown) using the MB/NB error catalogue, a business-rule engine and historical failure patterns.
2. **Analyses root cause instantly, when and only when it is needed**, by calling the bank's internal observability platform **Drishti AI** (BigQuery transaction + interface logs, GCP Cloud Logging, Kubernetes workload health, runbooks) through a **mandatory Safe Abstraction Layer** that strips every internal detail.
3. **Decides the resolution**: functional issue → immediate, plain-language guidance; known technical issue → predefined guidance with estimated recovery time; unknown / severe technical issue → sanitised RCA plus automatic **CRM** case and **ServiceNow** incident, with the reference returned to the customer.
4. **Responds in customer-safe language** (no service names, stack traces, pod names, infra or internal RCA ever reach the customer or the customer-facing LLM).
5. **Learns continuously** from outcomes, feedback, fingerprints and runbooks (RAG), under human-in-the-loop (HITL) control for ticket verification.

The architecture rests on one non-negotiable separation (**DESIGN DECISION DD-01**): **Drishti is the internal product** (SRE / Dev / QA / Platform / Security / L1–L3) that holds raw logs and infra signals; **CQRS is a thin, stateless, highly cached, customer-safe layer in front of it** that only ever consumes **sanitised** Drishti output. CQRS never queries raw logs, never stores logs, and never exposes internal terms.

Target outcomes: instant self-resolution for functional issues, first-time-fix improvement for technical issues, fewer avoidable complaints, lower contact-centre load, automatic and accurate CRM/ServiceNow tracking, and **80–95 % lower BigQuery/Cloud Logging cost** than an always-on RCA approach, because RCA runs only on explicit trigger conditions (§12).

---

## 2. Purpose, scope and audience

### 2.1 Purpose

Define the target architecture of CQRS at a level sufficient for architecture review, security review, cost approval and LLD authoring: components, responsibilities, interfaces, data, flows, NFRs, security, deployment, operations and governance.

### 2.2 In scope (v1)

| Area | Included |
|---|---|
| Channels | MB app (React Native) and NB web (React) for **logged-in customers (LI)** |
| Triggers | Automatic on failure events (payment, login, transaction drop, feature error) and manual via **Ask CQR / Get Help** |
| Modules | UPI, IMPS, NEFT/RTGS, Cards, BillPay/Recharge, Login/Auth, Fund Transfer, Standing Instructions, general queries, complaints |
| Resolution types | Functional guidance, known-technical guidance, unknown-technical RCA (sanitised), severity-high ticketing, intermittent retry guidance, system-wide outage banner |
| Integrations | Drishti Safe API (sanitised RCA), MB/NB business-rule catalogue, CRM, ServiceNow, Pub/Sub, BigQuery summary tables, Vector DB, Redis, PostgreSQL |
| Operations | Operations insights (failure trends, recurring issues, partner-bank performance, system health dashboards, proactive alerts), HITL ticket verification, cost monitoring |

### 2.3 Out of scope (v1) / roadmap

| Item | Status |
|---|---|
| Non-logged-in (NLI) journey — guided troubleshooting for unauthenticated users with optional transition to logged-in flow | **Future scope** (proposal deck) |
| Variant 2 — Agent at Admin Portal level (DBQ team, Virtual Care agents, Relationship Managers): knowledge search, customer information, case-handling assist, next-best-action, draft responses | **Roadmap** (same core, internal persona; see §5.5) |
| Screenshot / evidence upload from the customer | Future scope |
| Autonomous corrective actions that write to core banking (re-initiate payment, reversals) | Out of scope for CQRS v1; CQRS **proposes**, humans/existing flows **execute** (aligned with blueprint Action Registry, roadmap) |
| Contact-centre copilot, IVR, WhatsApp channels | Roadmap |
| Re-architecting core banking or payment rails as CQRS pattern | Never — core banking remains system of record |

### 2.4 Audience

Listed on the title block. Sections §15–§16 are written for Security/Compliance review, §17–§20 for Production Engineering and FinOps, §21 for AI governance.

---

## 3. References

| ID | Reference | Use |
|---|---|---|
| R-01 | CQRS AI Agent — Full Architecture for MB & NB (Draft 1, internal) | Purpose, operating model, agents, tools, ReAct loop, data sources, cost, KB/Vector design |
| R-02 | Final Architectural Clarification: Drishti = Internal Product, CQRS = Customer-Facing Product | Separation, Safe Abstraction Layer, reuse rules, safe messages |
| R-03 | CQRS AI Agent — Full System Architecture (2026) | Core components, Drishti components, sanitizer, 8-step data flow, NFRs, infra deployment |
| R-04 | CQRS RCA Trigger Diagram / RCA Trigger Decision (C1–C7, F1–F7) | §12 |
| R-05 | CQRS Resolution Flow Diagram (Cases A–D, response composer, ticketing flow, final output) | §11–§12 |
| R-06 | Poster: CQRS Resolution Flow (10 stages) — `CQRS-Resolution-Flow.md` | §9, §11 |
| R-07 | Poster: Log Optimization Architecture for CQRS (7 stages) | §13 |
| R-08 | Poster: CQRS AI Agent — End-to-End Sequence Flow (20 steps) | §11.1 |
| R-09 | Deck: AI-driven CQR Agent Proposal (Proposed Architecture — In-App PostLogin AI; 2 Possible Solution Variants; Prospective CQR Agentic Flow; Proposed CQR Process) | §5 |
| R-10 | Drishti AI — MBR / tool catalogue (ReAct SRE agent; BigQuery interface & transaction logs; fingerprinting; TTL cache; reads/min limiter; MAX_BYTES_BILLED; incremental roll-ups) | §10, §13, §20 |
| R-11 | `Autonomous-Banking-AI-Agent-BRD-PRD-HLD-LLD-Blueprint.md` v2.4 (TJSA) | Platform decisions reused: Go, CQRS Query/Command planes (§14.1.3), estate integration (Vol. X), regulatory register (0.6), guardrails (§33) |
| R-12 | `TJSA-Golang-Implementation-Plan.md` v2.2 | Package layout conventions (§17) |
| R-13 | RBI Master Directions (Digital Payment Security Controls 2021; IT Governance 2023; Outsourcing of IT Services 2023), CERT-In Directions 2022, DPDP Act 2023 / Rules 2025, RBI FREE-AI report 2025, PCI DSS | §16 |

---

## 4. Definitions and acronyms

| Term | Definition |
|---|---|
| CQRS | **Customer Query Resolution System** — the customer-facing product. The platform also applies the **CQRS architectural pattern** (Command Query Responsibility Segregation): a read/Query plane for explanations and status, a write/Command plane for tickets and feedback (§6, DD-04). |
| CQR / Ask CQR | Customer Query Resolution assistant entry point in MB/NB |
| Drishti AI | The bank's internal AI observability / SRE platform: ReAct RCA agent, BigQuery (transaction + interface logs), Cloud Logging, Kubernetes signals, fingerprinting, runbooks, Jira/ServiceNow for engineers. **Not customer-facing.** |
| Safe Abstraction Layer (SAL) / Sanitizer | Mandatory pipeline that converts Drishti's internal RCA into a customer-safe object (category, message, retry advice, ticket flag) with all internal detail removed |
| Safe RCA Object | The only artefact CQRS receives from Drishti (§14.1) |
| Functional error | Business-rule outcome (insufficient balance, daily limit, cooling period, memo/freeze, KYC pending, invalid UPI handle). No RCA. |
| Technical error | System-side failure (timeout, downstream dependency, database, config, auth service, null pointer). Known or unknown. |
| Fingerprint | Deterministic hash of normalised error attributes (module, error code, interface, failure class) used to recognise known patterns |
| Correlation ID | Mandatory request identifier propagated MB/NB → backend → Pub/Sub → BigQuery → Drishti → CQRS → CRM/ServiceNow |
| HITL | Human-in-the-loop — ticket verification and message-template approval by operations staff |
| LI / NLI | Logged-in / non-logged-in customer journey |
| MB / NB | Mobile Banking / Net (Internet) Banking |
| CRM | Customer relationship management system (customer issue management) |
| SNOW | ServiceNow (IT service management; incidents for technical issues) |
| ReAct | Reason + Act agent loop: plan → act → observe → repeat → resolve → learn |
| RAG | Retrieval-augmented generation (runbook/KB chunks and safe-reason embeddings) |
| DBQ | Digital Banking Queries team (internal persona, Variant 2) |
| RM | Relationship Manager |
| T-1 / T-2 / T-3 | Read-model tiers: Redis cache / PostgreSQL hot / BigQuery (blueprint convention) |

---

## 5. Business context and objectives

### 5.1 Problem statement (FACT, R-09)

Customers who hit a failure in MB/NB today receive a generic "Something went wrong" message, raise complaints, call the contact centre, or abandon the journey. Root cause is established manually by L1–L3 teams using logs, often hours later. With 5.5 crore customers and 1.5 crore daily logins across 65+ services, even a small failure rate produces a large complaint volume and support load.

### 5.2 Proposed CQR process (FACT, R-09)

- Introduce an **AI-powered virtual agent** that streamlines complaint resolution across NB and MB.
- The agent **analyses real-time system logs** (via Drishti), **identifies root cause instantly** and **guides the customer with clear, step-by-step fixes**.
- Whenever permitted, the agent performs **allowed corrective actions** automatically (CQRS v1: guidance and ticketing; core-banking writes are roadmap).
- Through real-time detection and guided resolution, the agent **prevents unnecessary complaints**, improves **first-time-fix rates** and **reduces load on support teams**.
- When customer intervention is still required, the agent **auto-creates and updates CRM cases**, ensuring tracking, handover and faster closure.

### 5.3 Goals and KPIs

| # | Goal | KPI (target to be baselined in Phase 0) |
|---|---|---|
| G1 | Instant self-resolution of functional failures | ≥ 70 % of functional failures resolved in-app without a ticket |
| G2 | Accurate, safe technical explanations | 0 internal-term leaks (automated leak test, §21.4); customer comprehension score ≥ 4/5 |
| G3 | Automatic, correct ticketing | ≥ 95 % of unknown/severe technical failures ticketed automatically with correct category; duplicate-ticket rate < 2 % |
| G4 | Reduced complaints and support load | 25–40 % reduction in failure-related complaints and L1 calls for in-scope modules |
| G5 | Latency | P95 ≤ 1.5 s functional, ≤ 2.5 s known technical, ≤ 6 s with sanitised RCA, ≤ 8 s with ticket creation; otherwise async completion |
| G6 | Cost | RCA runs only on triggers; BigQuery/Cloud Logging spend for CQRS 80–95 % below always-on RCA baseline; log ingestion reduced 50–60 % via exclusions |
| G7 | Availability | 99.95 % monthly for the Query plane; graceful degradation to safe generic messaging when any dependency is down |

### 5.4 User journey scenarios (FACT, R-09)

| Journey | Description | v1 |
|---|---|---|
| A. Logged-in user (LI) | AI agent assists authenticated customers using real-time logs (sanitised), personalised insights and action-driven guidance | **In scope** |
| B. Non-logged-in user (NLI) | Guided troubleshooting and contextual query handling for unauthenticated users, with optional transition to the logged-in flow for deeper resolution | **Future scope** |

Example customer queries: "My payment failed", "NEFT not working", "App error: Something went wrong", "Recharge is not successful", transaction failure, service error, feature not working, general query, raise a complaint.

### 5.5 Solution variants (FACT, R-09)

| Variant | Persona | Entry | Capabilities | Benefits | Status |
|---|---|---|---|---|---|
| 1 — Agent at App level | Customer / user (NB, MB) | Bank app → AI agent (in-app support) | Answers FAQs, guides transactions, troubleshooting, personalised recommendations, multilingual support; self-resolution (instant) or escalate to human support | Instant support, reduced call-centre load, improved CX, scalable and consistent | **This HLD** |
| 2 — Agent at Admin Portal level | DBQ team, Virtual Care agents, RMs and others | Admin portal → AI agent (internal support) | Search knowledge base, fetch customer information, assist in case handling, insights and next best action, draft responses/communication; faster case resolution or escalate to specialist team | Higher agent productivity, consistent and accurate responses, reduced turnaround time, better outcomes | Roadmap; reuses CQRS core with an internal persona and wider (still sanitised) detail |

### 5.6 Reconciliation with the original proposal (DESIGN DECISION DD-00)

The original proposal deck (R-09) showed an in-app post-login AI agent calling ELK logs, GCP Cloud Services/APIs, Azure DB queries and Common Services, storing CQR + agent logs in PostgreSQL, training a custom AI model and maintaining a vector database with a feedback loop. This HLD keeps every capability but places it correctly:

| Proposal element | Where it lives now |
|---|---|
| Fetch logs/data (ELK / GCP / DB queries) | **Drishti** (BigQuery, Cloud Logging, Kubernetes); CQRS consumes sanitised output only |
| Common Services shared enterprise APIs | Called by CQRS tools through the existing API gateway (business rules, customer context) |
| PostgreSQL storing CQR + agent logs | CQRS PostgreSQL stores **customer-safe results, summaries, tickets and audit** only — never raw logs |
| Vector database of queries/responses | CQRS Knowledge layer (pgvector) stores embeddings of **safe reasons, functional patterns, customer error mappings, retry rules, advice patterns** |
| Custom AI model training | Replaced by: deterministic rules + shallow intent classifier + foundation LLM via Model Gateway + RAG; continuous learning via feedback loop and pattern promotion (§10.13, §21) |
| Feedback loop (positive/negative feedback, retrain) | Retained: `POST /v1/cqrs/c/feedback`, learning service, HITL review |

---

## 6. Architecture principles and key design decisions

### 6.1 Principles

| # | Principle | Consequence |
|---|---|---|
| P1 | **Customer safety first** | Nothing internal (service names, stack traces, pods, namespaces, clusters, deployments, SQL, file paths, CI/CD, cost data) is ever exposed to the customer or injected into the customer-facing LLM |
| P2 | **Thin front, heavy back** | CQRS is thin, stateless, API-driven, ultra-fast, highly cached; Drishti does the heavy, log-intensive analysis |
| P3 | **Deterministic before generative** | Error catalogue, business rules, fingerprints and templates decide; the LLM phrases and only within validated templates |
| P4 | **RCA on demand** | Expensive BigQuery/Cloud Logging analysis runs only when trigger conditions hold (§12) |
| P5 | **Correlation everywhere** | Correlation ID is mandatory from the app to the ticket |
| P6 | **Separation of read and write** | Query plane (explain/status) and Command plane (tickets/feedback) are separate APIs, models and scaling groups |
| P7 | **Human in the loop** | Ticket verification, template approval and kill switches are operated by humans |
| P8 | **Reuse the estate** | Existing edge chain, auth, GKE/ASM, Pub/Sub → BigQuery telemetry, CRM and ServiceNow are reused; no parallel platforms |
| P9 | **Cost is a design constraint** | Exclusions, partitioning/clustering, pre-aggregation, sampling/caching, retention tiers, budget alerts are architectural, not after-thoughts |
| P10 | **Everything auditable** | Every decision, sanitisation, message and ticket is logged with correlation ID for internal audit |

### 6.2 Key design decisions

| ID | Decision | Rationale | Alternatives rejected |
|---|---|---|---|
| DD-01 | **Drishti stays internal; CQRS is a separate customer-facing product that consumes only sanitised Drishti output** | Drishti contains raw logs, stack traces, infra, CI/CD, cost, security posture, remediation actions and engineer-facing Jira/SNOW detail — none may reach retail customers | Exposing Drishti APIs directly to MB/NB; building a second log platform for CQRS |
| DD-02 | **Safe Abstraction Layer is mandatory and sits on the Drishti side of the trust boundary** (owned jointly by Drishti and CQRS teams; schema-enforced) | Fail-closed: if sanitisation fails, CQRS falls back to a generic safe message; raw data never crosses the boundary | Sanitising inside CQRS after receiving raw RCA |
| DD-03 | **CQRS never queries BigQuery or Cloud Logging directly and never stores logs**; it reads pre-aggregated **summary tables** and the Safe RCA Object | Cost (TB→PB growth in Postgres), security, latency | Postgres log store; direct BQ access from CQRS |
| DD-04 | **CQRS pattern: Query plane `/v1/cqrs/q/**` and Command plane `/v1/cqrs/c/**`** | Independent scaling (reads ≫ writes), stricter controls on writes (idempotency keys, HITL), aligned with blueprint §14.1.3 | Single REST surface |
| DD-05 | **RCA is triggered only by conditions C1–C7 and suppressed by F1–F7** (§12) | 80–95 % lower BQ/Logging cost; lower latency for the majority path | Always-on RCA per failure |
| DD-06 | **Resolution Engine is a bounded ReAct agent with a fixed tool catalogue; LLM may propose, never execute** | Explainability, safety, latency budgets | Free-form agent with write tools |
| DD-07 | **Go for all CQRS services** (blueprint 0.4); Python allowed for offline evaluation and embedding jobs | Estate alignment, concurrency, static binaries | Node/Python services |
| DD-08 | **pgvector on Cloud SQL as Vector DB** (OPTION: Milvus / Weaviate if scale or ANN latency requires) | One managed store for summaries + embeddings; operational simplicity | Separate vector cluster from day 1 |
| DD-09 | **Functional → no ticket; Technical unknown/severe → CRM case + ServiceNow incident; System-wide outage → ServiceNow critical alert + in-app banner** | Matches support operating model | Ticket everything |
| DD-10 | **Tickets contain safe customer-friendly summaries plus the correlation ID**; engineers pivot to Drishti using the correlation ID for internal RCA | Keeps CRM/SNOW customer-safe while giving engineers a path to full detail | Copying internal RCA into CRM |
| DD-11 | **Model Gateway with in-region foundation model (Vertex AI, asia-south1) and versioned prompt registry; outputs validated against templates and a forbidden-term list** | Residency, governance, leak prevention | Direct LLM calls from services |
| DD-12 | **Cache sanitised RCA per fingerprint/correlation (TTL) and per-customer resolution results** | Duplicate RCA avoided (F7), latency | No cache |
| DD-13 | **HITL ticket verification queue for low-confidence or high-impact tickets; auto-create otherwise** | Accuracy and accountability | Fully manual or fully automatic |
| DD-14 | **Pub/Sub for async work (ticket creation, learning, projections) with transactional outbox** | Reliability at 100k rps, decoupling | Synchronous ticket creation on the hot path |

---

## 7. Requirements summary

Full acceptance criteria live in the LLD test plan; IDs are used for traceability (§25).

### 7.1 Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Accept query/failure events from MB and NB with channel, customer ID (token-derived), transaction ID, device context, error code/message, module, timestamp and **mandatory correlation ID** | Must |
| FR-02 | Authenticate (JWT from channel session; mTLS service-to-service), validate, PII-mask, rate-limit and fraud-check every request | Must |
| FR-03 | Classify intent as functional / technical / unknown using error-code mapping, business-rule catalogue, telemetry and a shallow classifier | Must |
| FR-04 | Resolve functional failures immediately with customer-friendly message and clear steps, with **no RCA and no logs** | Must |
| FR-05 | Resolve known technical failures with predefined guidance, estimated recovery time and optional retry-after | Must |
| FR-06 | Evaluate RCA trigger conditions (C1–C7 / F1–F7) before any RCA call | Must |
| FR-07 | Retrieve the Safe RCA Object from Drishti via the Safe API; never retrieve raw logs | Must |
| FR-08 | Compose customer-safe responses: business reason, next best action, retry guidance, ticket confirmation; forbidden terms blocked | Must |
| FR-09 | Create CRM customer case and ServiceNow incident automatically for unknown/severe technical failures; return reference IDs to the customer | Must |
| FR-10 | Show "incident ongoing" banner for system-wide outages; suppress duplicate tickets | Must |
| FR-11 | Provide ticket status to the customer (`GET /v1/cqrs/q/tickets/{ref}`) and notifications on update | Should |
| FR-12 | Capture customer consent before creating a CRM case where policy requires | Must |
| FR-13 | Capture customer feedback (helpful / not helpful, free text) and feed the learning loop | Should |
| FR-14 | Maintain Knowledge & Vector layer of safe reasons, functional patterns, error mappings, retry rules, advice patterns, runbook chunks | Must |
| FR-15 | Operations insights: failure trends, recurring issues, partner-bank performance, system-health dashboards, proactive alerts | Should |
| FR-16 | HITL queue for ticket verification and message-template approval | Must |
| FR-17 | Multilingual customer messages (template-driven; English + Hindi in v1, others by configuration) | Should |
| FR-18 | Admin: manage error catalogue, templates, rules, forbidden terms, feature flags, kill switch | Must |

### 7.2 Non-functional requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Throughput | 100k requests/s peak at the Query plane (ASSUMPTION; sized for 1.5 crore daily logins with failure-burst multipliers) |
| NFR-02 | Latency | §5.3 G5 budgets; async fallback beyond 8 s |
| NFR-03 | Availability | 99.95 % Query plane; 99.9 % Command plane; degrade to safe generic messaging |
| NFR-04 | Statelessness | All CQRS services stateless; state in Redis/PostgreSQL/Pub/Sub |
| NFR-05 | Security | mTLS internal, token-based gateway, strict PII removal, RBAC, audit logs, secrets in Secret Manager |
| NFR-06 | Compliance | No raw logs processed by CQRS; all internal details removed; data residency in India regions; DPDP purpose limitation |
| NFR-07 | Cost | CQRS CPU minimal; Vector DB holds embeddings only; BigQuery cost controlled via Drishti TTL cache, sampling, MAX_BYTES_BILLED, partition/cluster; budget alerts |
| NFR-08 | Observability | OpenTelemetry traces/metrics/logs with correlation ID; SLO dashboards; leak-detection alerts |
| NFR-09 | DR | RPO ≤ 5 min, RTO ≤ 30 min; active-passive across asia-south1 / asia-south2 |
| NFR-10 | Auditability | Every decision and message reproducible from audit log for 180 days online (CERT-In), archive per policy |
| NFR-11 | Explainability | Each response carries decision trace (category, rule/fingerprint/RCA source, template ID, confidence) in internal audit, not to customer |
| NFR-12 | Accessibility & language | Messages meet app accessibility standards; templates localised |

---

## 8. System context

### 8.1 Context diagram (C4 level 1)

```mermaid
flowchart LR
    CUST(["Customer<br/>5.5 Cr users"])
    subgraph CH["Channels"]
        MB["Mobile Banking App<br/>(React Native) — Ask CQR"]
        NB["Internet Banking<br/>(React) — Ask CQR"]
    end
    subgraph CQRSBOX["CQRS — Customer Query Resolution System (customer-facing)"]
        CQRS["CQRS services<br/>Gateway · Intake · Intent · Resolution Engine ·<br/>Explanation · Ticket Orchestrator · Knowledge"]
    end
    SAL["Safe Abstraction Layer<br/>(Sanitizer) — trust boundary"]
    subgraph INT["Internal platforms (not customer-facing)"]
        DR["Drishti AI<br/>ReAct RCA engine, fingerprinting,<br/>runbooks, workload health"]
        BQ[("BigQuery<br/>transaction + interface logs,<br/>summary tables")]
        CL[("Cloud Logging<br/>app + nginx logs")]
        K8S["GKE workload health"]
        CS["MB/NB backend services (65+)<br/>Common Services · Business rules"]
    end
    CRM["CRM<br/>customer case management"]
    SNOW["ServiceNow<br/>IT service management"]
    OPS(["Operations / DBQ / SRE<br/>HITL, dashboards"])

    CUST --> MB & NB
    MB & NB -->|"HTTPS via existing edge chain<br/>(GLB→WAF→NGINX→ALB→Istio)"| CQRS
    CQRS <-->|"Safe RCA Object only"| SAL
    SAL <--> DR
    DR --> BQ & CL & K8S
    CS -->|"req/resp telemetry via Pub/Sub"| BQ
    CQRS -->|"business rules, customer context"| CS
    CQRS -->|"summary tables (read)"| BQ
    CQRS -->|"create/update case"| CRM
    CQRS -->|"create/update incident"| SNOW
    CRM <-->|"status sync"| SNOW
    OPS --> CQRS
    OPS --> DR
```

### 8.2 Actors and external systems

| Actor / system | Role | Interface |
|---|---|---|
| Customer (LI) | Raises query or is auto-routed on failure | MB/NB UI |
| MB app / NB web | Embed CQR Assistant; collect context; render response; show banner/ticket reference | `/v1/cqrs/q/**`, `/v1/cqrs/c/**` |
| Existing edge chain | GLB → firewall → WAF → ILB → NGINX (rate limiting, device-id bucket hashing) → ALB → Istio ingress → VirtualService (FACT, blueprint S5) | Routes `cqrs.*` hosts/paths |
| Drishti AI | Internal RCA, fingerprints, runbooks, workload health, Jira/SNOW for engineers | Safe API (`/api/drishti/safe-rules/resolve`, `/cqr/safe-rca`) |
| BigQuery | Raw logs (Drishti only) + CQRS summary tables (CQRS read) | Summary tables / projections |
| Cloud Logging | App and nginx logs (Drishti only, on demand) | — (never from CQRS) |
| GKE | Workload health signals (Drishti), CQRS hosting | — |
| Common Services / MB-NB backends | Business rules (cooling periods, limits, memo), customer context, module rules | REST/gRPC via API gateway |
| CRM | Customer issue management: create/update ticket, link transaction ID, notifications, consent | REST adapter |
| ServiceNow | Create incident, assign to support teams, track technical resolution, sync with CRM, update customer | Table/Import-Set API adapter |
| Operations / DBQ / SRE | HITL verification, template approval, dashboards, kill switch | Admin console |

---

## 9. Logical architecture

### 9.1 Layered view

```mermaid
flowchart TB
    subgraph L1["Layer 1 — Channel"]
        A1["MB / NB app · CQR Assistant SDK<br/>auto-trigger on failure · Ask CQR · consent · banner · ticket status"]
    end
    subgraph L2["Layer 2 — Edge (existing estate)"]
        A2["GLB → WAF → NGINX → ALB → Istio ingress<br/>TLS, WAF rules, coarse rate limits, device bucket routing"]
    end
    subgraph L3["Layer 3 — CQRS Gateway"]
        A3["Authentication (JWT/OAuth, mTLS) · Request validation & enrichment ·<br/>PII masking · Rate limiting & throttling · Fraud guard · Routing to Query/Command planes"]
    end
    subgraph L4["Layer 4 — CQRS Core (customer-facing microservices)"]
        direction LR
        B1["Query Intake Service"]
        B2["Intent Detection &<br/>Classification Engine"]
        B3["Resolution Engine<br/>(Autonomous CQRS Agent — ReAct)"]
        B4["RCA Trigger Gate"]
        B5["Customer Error Explanation<br/>Engine / Response Composer"]
        B6["Ticket Orchestrator<br/>(CRM + ServiceNow, HITL)"]
        B7["Knowledge & Vector layer"]
        B8["Business Rules client"]
        B9["Learning & Feedback"]
        B10["Admin & Ops Insights"]
    end
    subgraph L5["Layer 5 — Safe Abstraction Layer (trust boundary)"]
        A5["Sanitizer: strip PII, infra, service names, stack traces, namespaces/pods/clusters ·<br/>map technical RCA → functional reason · map internal error → customer message · map → CRM/SNOW category"]
    end
    subgraph L6["Layer 6 — Internal Drishti platform (not customer-facing)"]
        A6["Log ingestion (BigQuery txn + interface, Cloud Logging) · error fingerprinting & clustering ·<br/>ReAct autonomous RCA · workload health (K8s) · deployment correlation · runbook reasoning ·<br/>cost & performance telemetry · internal Jira/SNOW"]
    end
    subgraph L7["Layer 7 — Data & ticketing"]
        direction LR
        D1[("PostgreSQL<br/>safe results, summaries,<br/>tickets, audit")]
        D2[("Redis<br/>cache, rate limits,<br/>frequency windows")]
        D3[("pgvector<br/>embeddings")]
        D4[("BigQuery<br/>summary tables")]
        D5["Pub/Sub<br/>async jobs & events"]
        D6["CRM"]
        D7["ServiceNow"]
    end
    L1 --> L2 --> L3 --> L4
    L4 <--> L5 <--> L6
    L4 --> L7
```

### 9.2 Container view (C4 level 2)

```mermaid
flowchart LR
    subgraph APP["MB / NB"]
        SDK["CQR Assistant SDK"]
    end
    subgraph GKE_CQRS["GKE namespace: cqrs (asia-south1, multi-zone)"]
        GW["cqrs-gateway"]
        INTAKE["cqrs-intake"]
        INTENT["cqrs-intent"]
        RES["cqrs-resolution<br/>(ReAct orchestrator)"]
        GATE["cqrs-rca-gate"]
        EXPL["cqrs-explain"]
        TICKET["cqrs-ticket"]
        KNOW["cqrs-knowledge"]
        RULES["cqrs-rules"]
        LEARN["cqrs-learning"]
        PROJ["cqrs-projection-workers"]
        ADMIN["cqrs-admin"]
        MGW["model-gateway"]
    end
    subgraph GKE_DR["GKE namespace: drishti (internal)"]
        SAFE["drishti-safe-api<br/>(Safe Abstraction Layer)"]
        DRE["drishti-rca-engine"]
    end
    subgraph DATA["Managed data services"]
        PG[("Cloud SQL PostgreSQL<br/>+ pgvector")]
        RD[("Memorystore Redis")]
        PS["Pub/Sub"]
        BQS[("BigQuery<br/>cqrs_summary dataset")]
        BQR[("BigQuery raw logs<br/>(Drishti only)")]
        CLG[("Cloud Logging")]
        SM["Secret Manager"]
        VX["Vertex AI"]
    end
    CRM["CRM"]
    SNOW["ServiceNow"]
    CS["Common Services /<br/>MB-NB backends"]

    SDK -->|HTTPS| GW
    GW --> INTAKE --> INTENT --> RES
    RES --> GATE
    RES --> RULES --> CS
    RES --> KNOW --> PG
    GATE -->|"only if triggered"| SAFE
    SAFE --> DRE
    DRE --> BQR & CLG
    RES --> EXPL --> MGW --> VX
    RES --> TICKET
    TICKET --> PS
    PS --> TICKET
    TICKET --> CRM & SNOW
    RES --> RD
    GW --> RD
    PROJ --> BQS
    PROJ --> PG
    LEARN --> PG
    PS --> LEARN
    ADMIN --> PG
    GKE_CQRS --> SM
```

### 9.3 Mapping to the 10-stage resolution-flow poster (R-06)

| Poster stage | Logical component(s) |
|---|---|
| 1 Mobile Banking App / Net Banking | CQR Assistant SDK |
| 2 CQRS API Gateway | cqrs-gateway (auth, rate limit, fraud checks, validation & enrichment, routing) |
| 3 Intent Detection Engine | cqrs-intake + cqrs-intent (NLP & text analysis, module classification, issue type, context extraction, customer profile & history) |
| 4 Safe RCA Fetch | cqrs-rca-gate + Drishti Safe API (query optimised log summaries, error patterns from Vector DB, runbooks, service health, sanitised RCA) |
| 5 Resolution Engine | cqrs-resolution + cqrs-rules (business rules, RCA analysis, next best action, explanation, ticket decision) |
| 6 Functional or Technical? | cqrs-intent decision + resolution decision tree |
| 7 Error Classification (known / unknown) | fingerprint lookup in summary tables |
| 8 Supporting Data Sources | BigQuery summary tables, Cloud Logging (via Drishti), GKE health (via Drishti), Knowledge Base & Runbooks |
| 9 Ticketing Systems | cqrs-ticket → CRM + ServiceNow |
| 10 Customer-Safe Output | cqrs-explain + SDK rendering |

---

## 10. Component design

Each component lists: purpose, responsibilities, inputs/outputs, key interfaces, state, scaling, failure behaviour.

### 10.1 CQR Assistant SDK (MB / NB)

- **Purpose:** embed CQRS in the channel without changing the app's auth or edge.
- **Responsibilities:** show the CQR Assistant icon; **trigger automatically on failure events** or on **Ask CQR / Get Help**; build the payload (channel, customer token, transaction ID, device context, error code/message, module, timestamp, correlation ID — mandatory; screenshot upload future scope); render the response (cause, next step, retry instructions, ticket confirmation); show the system-wide incident banner; collect consent and feedback; poll ticket status.
- **Interfaces:** `POST /v1/cqrs/q/resolve`, `GET /v1/cqrs/q/resolutions/{id}`, `GET /v1/cqrs/q/status-banner`, `POST /v1/cqrs/c/tickets`, `GET /v1/cqrs/q/tickets/{ref}`, `POST /v1/cqrs/c/feedback`.
- **Failure behaviour:** if CQRS is unreachable, show the app's standard error with "Try again" and an offline "Raise a complaint" link; never block the banking flow.

### 10.2 CQRS API Gateway (`cqrs-gateway`)

- **Purpose:** secure, scalable entry point behind the existing edge chain.
- **Responsibilities:** authentication (channel JWT/OAuth token validation; mTLS inside the mesh); request validation and enrichment (schema, module, app version normalisation); **PII masking** before anything is logged; **rate limiting & throttling** (per customer, per device, per module, global); **fraud guard** (velocity anomalies, scripted abuse, blocked devices, suspicious patterns handed to the fraud service); routing to Query vs Command plane; correlation ID enforcement (reject if absent, never generate silently in production).
- **State:** Redis token buckets; deny lists.
- **Scaling:** HPA on RPS and CPU; stateless.
- **Failure behaviour:** Redis down → local fallback limiter with conservative limits; auth service down → reject with retryable 503 (never bypass auth).

### 10.3 Query Intake Service (`cqrs-intake`)

- **Purpose:** lightweight, horizontally scalable ingestion of resolution requests.
- **Responsibilities:** persist the request (masked) with status `RECEIVED`; de-duplicate by `(correlationId, errorCode)` within a short window; **duplicate cached result** short-circuit (F7); normalise metadata; publish `cqrs.resolution.requested` for analytics; hand off to intent classification synchronously.
- **Outputs:** `resolution_request` row; `resolutionId`.

### 10.4 Intent Detection & Classification Engine (`cqrs-intent`)

- **Purpose:** answer three questions — *Is this functional? Is this technical? Is this a known pattern?*
- **Inputs:** error code/message, module (UPI, NEFT, IMPS, Cards, Login, BillPay, Payments), transaction ID, telemetry summary, customer profile & history (recent failures, cooling periods), free text (for Ask CQR).
- **Method (ordered, deterministic first):**
  1. **Error-code mapping** against the MB/NB error catalogue & rulebooks → `FUNCTIONAL | TECHNICAL | UNKNOWN`, module, candidate template.
  2. **Business-rule engine** check (cooling periods, limits, memo/freeze, KYC, daily limit) → functional confirmation.
  3. **Fingerprint lookup** in `fingerprint_summary` / `error_summary` → known/unknown.
  4. **Shallow ML classifier + NLP** (LLM + rules) for free-text queries and ambiguous codes; output constrained to the taxonomy.
  5. **Context extraction** (error code, txn ID, device info) and **customer profile & history** lookup.
- **Outputs:** `IntentDecision {issueType, module, known, fingerprint, confidence, candidateTemplateId, extractedContext}`.
- **Routing:** Functional → immediate resolution; Technical → resolution pipeline; Unknown → resolution pipeline with RCA gate.

### 10.5 Resolution Engine — Autonomous CQRS Agent (`cqrs-resolution`)

- **Purpose:** the "brain" of CQRS (customer-facing). Borrowed from Drishti's ReAct agent pattern ("plan → act → observe → repeat"), adapted for MB/NB and bounded.
- **Responsibilities:** invoke sanitised Drishti signals (through the gate), apply MB business rules, cool-off periods, account rules and channel rules; determine next-best action; decide whether a ticket is needed; convert functional failures to customer-friendly explanations; convert technical disruptions to "system issue" messaging; map RCA categories to customer actions (retry, wait, cancel).
- **Sub-agents (logical roles inside the orchestrator, FACT R-01):**

| Sub-agent | Role | Tools |
|---|---|---|
| Functional Resolution Agent | Business-rule outcome → immediate guidance | `business_rule_engine`, `get_customer_context`, `search_safe_patterns` |
| Technical Failure RCA Agent | Decide/consume sanitised RCA | `evaluate_rca_triggers`, `get_safe_rca`, `get_service_health_summary`, `get_partner_bank_status` |
| Knowledge Base Retrieval Agent | RAG over safe reasons, runbook-derived guidance, KB articles | `search_runbooks` (sanitised chunks), `search_similar_errors` |
| Ticket Trigger Agent | Decide ticketing and build safe payloads | `propose_crm_ticket`, `propose_snow_ticket` |
| Validation & Governance Engine | Policy checks, forbidden-term validation, confidence thresholds, HITL routing, audit | `validate_response`, `log_decision` |

- **Tool catalogue (adapted from Drishti's catalogue; FACT R-01, with CQRS placement):**

| Purpose | Drishti tool (internal) | CQRS tool (customer-safe equivalent) |
|---|---|---|
| Fetch logs | `get_transaction_logs` (BQ), `get_interface_logs` (BQ), `get_app_logs` (GCP) | **Not available to CQRS**; replaced by `get_safe_rca` (Drishti runs them internally) |
| RAG | `search_runbooks` | `search_runbooks` over **sanitised** runbook chunks |
| Correlation | `search_similar_errors` | `search_similar_errors` over safe-reason embeddings and fingerprint summaries |
| Deployment health | `get_workload_health` (K8s) | `get_service_health_summary` (summary table; no pod/namespace detail) |
| Functional validation | `business_rule_engine` (cooling periods, memos, limits) | `business_rule_engine` |
| Final action | `propose_crm_ticket`, `propose_snow_ticket`, `propose_customer_resolution` | Same names; outputs go to Ticket Orchestrator / Response Composer |

- **ReAct loop (bounded):** Plan (identify issue type) → Act (rules, pattern search, gate/RCA, health summary) → Observe (evaluate data) → Repeat (max 3 iterations, token and time budgets) → Resolve (customer response or ticket) → Learn (store evidence + embedding for future efficiency).
- **State:** none between requests; per-request context in memory; caches in Redis.
- **Failure behaviour:** any tool timeout → degrade to the best safe response available (template by category) and flag `degraded=true` in audit.

### 10.6 RCA Trigger Gate (`cqrs-rca-gate`)

- **Purpose:** implement the exact decision logic that runs **before** any expensive RCA (BigQuery + Cloud Logging), optimised for cost and throughput at 5.5 crore customers (R-04).
- **Inputs:** `IntentDecision`, fingerprint, failure frequency window (Redis), `kubernetes_status` / `service_health_summary`, `partner_bank_status`, correlation-anomaly flags, anomaly-detection flags from Drishti summaries, customer "request support" flag.
- **Output:** `RCADecision {run: bool, severity: NORMAL|HIGH, reasons: [C1..C7] | suppressedBy: [F1..F7]}`.
- Full logic in §12.

### 10.7 Safe RCA Fetch (Drishti Safe API client)

- **Purpose:** obtain insights **sanitised** — "fetches safe, customer-friendly RCA insights without exposing internal details".
- **Calls:** `POST /api/drishti/safe-rules/resolve` with `{correlationId, errorCode, transactionId, minimal metadata}`; `GET /cqr/safe-rca?correlationId=X` for cached/async results.
- **Drishti performs internally:** query BigQuery logs, Cloud Logging, interface logs, transaction logs, K8s workload health, deployment health, runbook lookup, error-fingerprint match, RCA generation, then **sanitisation** → `safeCategory, safeMessage, retryLogic, ticketFlags`.
- **CQRS receives only the Safe RCA Object** (§14.1). Timeouts: 2.5 s sync budget; beyond that CQRS switches to async (`202 Accepted`, result pushed/polled).

### 10.8 Safe Abstraction Layer — Sanitizer (`drishti-safe-api`)

**The most important component** (R-03). Sits at the Drishti/CQRS trust boundary and is schema-enforced in both directions.

| Removes (never crosses) | Keeps (safe for customers) |
|---|---|
| PII; pod names; namespace; cluster; service identifiers; deployment IDs; stack traces; SQL statements; internal error messages; file paths; function names; memory dumps; exception traces; debug logs; sensitive metadata; developer notes; CI/CD signals; cost/infra details; internal code paths; pod restarts; K8s events; infra RCA; GitHub repo names; SNOW internal ticket fields; FinOps data; developer troubleshooting steps | failure category (functional/system); high-level impact; whether the system is stable; whether retry is meaningful; what the next step is; ticket requirement; estimated recovery window; impact level for SNOW |

**Functions:** remove PII → strip infra details → strip service names → strip namespaces/pods/clusters → remove internal contexts → convert technical RCA → functional reason → map internal error → customer-friendly message → map internal error → SNOW/CRM category → extract only actionable guidance → validate against output schema and forbidden-term list → emit sanitised output (functional cause).

**Reuse rules (FACT R-02):** reuse ONLY error fingerprinting, high-level RCA category (e.g., DOWNSTREAM_DEPENDENCY, CONFIG_ERROR), business-level failure patterns learned from logs, customer-impact metrics from transaction telemetry (BigQuery), correlation with deploys (mapped only to "system issue"), runbook knowledge (mapped to customer messages), anomaly detection (mapped to "system unstable"), prediction (surfacing only "some services are unstable, try again in a few minutes"). NEVER reuse directly: internal stack trace, internal code paths, pod restarts, deployment names, namespace, service names, internal error messages, raw log text, K8s events, infra RCA, cluster info, GitHub repo names, SNOW internal fields, cost/FinOps, developer troubleshooting steps.

**Failure behaviour:** schema or forbidden-term validation failure → the object is dropped, `SANITIZE_FAILED` is returned, CQRS uses the generic safe message for the category, and an internal alert is raised. **Fail closed.**

### 10.9 Customer Error Explanation Engine / Response Composer (`cqrs-explain`)

- **Purpose:** convert internal RCA / decisions into customer-safe language; generate the final response.
- **Inputs:** resolution decision, Safe RCA Object, template catalogue, locale, channel.
- **Outputs:** `customerMessage`, `nextBestAction`, `retryGuidance`, `estimatedResolutionTime`, `ticketReference`, `shouldRetry`, `retryAfterSeconds`, `uiHints` (deep link to add funds, update KYC, etc.).
- **Rules:** template-first; LLM paraphrase (via Model Gateway) only for free-text queries and only from approved templates; output **validated** against the forbidden-term list and schema before release; multilingual via templates.
- **Examples (FACT R-03):**

| Internal (Drishti) | CQRS customer message |
|---|---|
| Downstream dependency timeout due to LB backend throttling | "The partner bank is taking longer than expected to respond. You may retry after a few minutes." |
| Pod CrashLoopBackOff due to missing ConfigMap | "We're fixing an issue on our systems. Please try again shortly." |
| Database connection refusal (max connections hit) | "We're experiencing heavy traffic on our system. Please wait a moment and retry." |

Message catalogue and forbidden terms in Appendix A and B.

### 10.10 Business Rules Engine client (`cqrs-rules`)

- **Purpose:** functional validation using the MB/NB functional rules DB (cooling periods, limits, account & transaction rules, module-specific rules, error → functional mapping, next-best-action rules).
- **Implementation:** adapter to the existing MB/NB rule services through Common Services; local cache (Redis, short TTL) of static rule tables; versioned rule snapshots for audit.

### 10.11 Ticket Orchestrator (`cqrs-ticket`) with HITL

- **Purpose:** create and track CRM cases and ServiceNow incidents when required; never on the hot path.
- **Decision (FACT R-02/R-05):** Functional issue → no ticket. Technical issue (unknown / severity high) → **auto CRM + SNOW**. System-wide outage → **auto SNOW critical alert** + banner; customer tickets de-duplicated against the incident.
- **Populated fields:** category; sanitised reason; customer correlation ID; safe-format summary; runtime evidence (stripped); impact level; error code; root-cause category (safe); runbook references (IDs only); suggested fix (safe). **Never** internal stack traces or internal logs (DD-10).
- **CRM:** create customer ticket, update status, link with transaction ID, customer notifications, capture consent.
- **ServiceNow:** create incident, assign to support teams, track technical resolution, sync status with CRM, update customer.
- **HITL:** tickets below confidence threshold or above impact threshold go to a verification queue (Ops console) before creation; SLA-timed auto-escalation if unverified.
- **Reliability:** transactional outbox → Pub/Sub → idempotent adapters; retries with backoff; dedup by `(fingerprint, window)` and `(correlationId)`; DLQ with alerting.

### 10.12 Knowledge & Vector layer (`cqrs-knowledge`)

- **Why needed (FACT R-01):** logs are huge (crores per day); frequent failures need faster lookup, RAG grounding, pattern detection, trend correlation.
- **CQRS stores (safe):** embeddings of safe reasons; functional patterns; customer error mappings; retry-logic rules; advice patterns; sanitised runbook chunks; KB articles; customer-issue history (masked); transaction/interface failure patterns (aggregated); deployment failure patterns (as "system issue" classes only); error fingerprints (from Drishti, ID + category only).
- **CQRS does not store:** raw logs, stack traces, internal RCA, infra metadata.
- **Benefits:** quick lookup of similar past customer complaints, personalised next-best action, reduced latency.
- **Storage (DD-08):** PostgreSQL for structured audit/history/summaries/RCA outputs/tickets; pgvector for semantic search (OPTION Milvus/Weaviate); BigQuery for raw logs (Drishti only — "never move logs to Postgres").

### 10.13 Learning & Feedback (`cqrs-learning`)

- Consumes `cqrs.resolution.completed`, `cqrs.feedback.received`, ticket outcomes; updates fingerprint statistics, promotes **unknown → known** patterns after HITL approval, refreshes embeddings, updates template effectiveness; feeds Drishti with anonymised customer-impact metrics; produces evaluation datasets (§21).

### 10.14 Admin & Operations Insights (`cqrs-admin`)

- Error catalogue, templates, forbidden terms, rules snapshots, feature flags, kill switch, HITL queue, banner control, dashboards (failure trends, recurring issues, partner-bank performance, system-health, proactive alerts), cost dashboards and budget alerts.

### 10.15 Projection workers (`cqrs-projection-workers`)

- Build/refresh the T-2 read models in PostgreSQL from BigQuery summary tables (15-minute heartbeat incremental roll-ups) and from Pub/Sub events: `error_summary`, `error_fingerprint`, `module_failure_rollup`, `partner_bank_status`, `service_health_summary`, `correlation_lookup`, `kubernetes_status` (sanitised health flags only).

---

## 11. End-to-end flows

### 11.1 Main sequence — customer query to resolution or ticket (20 steps, R-08)

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer (MB/NB)
    participant GW as CQRS API Gateway
    participant AG as CQRS Agent (Resolution Engine)
    participant SAL as Safe Sanitization Layer
    participant DR as Drishti RCA Engine (internal)
    participant BQ as BigQuery
    participant CL as Cloud Logging
    participant K8 as Kubernetes (GKE)
    participant CRM as CRM
    participant SN as ServiceNow

    C->>GW: Submit query / failure (transactionId, errorCode, module, message, deviceInfo, correlationId)
    GW->>AG: Validated request (sanitized payload)
    AG->>AG: Analyze request (intent, customer context)
    AG->>SAL: Request RCA (transactionId, errorCode, correlationId) — only if RCA gate says run
    SAL->>DR: Forward (internal)
    DR->>BQ: Query transaction & interface logs (filtered by time, correlationId)
    BQ-->>DR: Logs & error data
    DR->>CL: Fetch application & nginx logs (error patterns, log samples)
    CL-->>DR: Relevant log entries
    DR->>K8: Check workload health (pod status, deployments, recent events)
    K8-->>DR: Workload status
    DR-->>SAL: RCA result (internal details: root cause, error category, impacted service, runbook reference, severity)
    SAL-->>AG: Sanitized output (customer-safe reason, guidance, action, ticket flag)
    AG->>AG: Resolution decision (functional vs technical, next best action)
    alt Ticket required
        AG->>CRM: Create CRM ticket (customer details, issue summary, sanitized RCA)
        CRM-->>AG: CRM ticket ID (e.g., CRM123456)
        AG->>SN: Create ServiceNow incident (reference CRM ticket)
        SN-->>AG: ServiceNow ticket ID (e.g., INC789101)
    end
    AG-->>GW: Customer response (message, next steps, ticket info if applicable)
    GW-->>C: Display resolution — e.g., "Your payment could not be processed due to insufficient balance. Please add funds and try again."
    GW-->>C: Show ticket confirmation — "We have created a ticket for your issue. Reference ID: CRM123456. We will keep you updated."
```

Legend from the poster: 1 Customer query → 2 Intelligent analysis → 3 Deep RCA (internal) → 4 Safe & customer-friendly → 5 Ticketing (if needed) → 6 Instant resolution.

### 11.2 Eight-step data flow (R-03)

| Step | Action |
|---|---|
| 1 Customer action | Payment fails → MB app sends `correlationId, transactionId, errorCode` (+ module, timestamp, minimal metadata) |
| 2 CQRS intake | Validates request, classifies intent |
| 3 CQRS → Safe Drishti API | Input: `errorCode, transactionId, correlationId, minimal metadata` (only if RCA triggered) |
| 4 Drishti internal processing | Query BigQuery logs, Cloud Logging, interface logs, txn logs, K8s workload health, deployment health, runbook lookup, error-fingerprint match, RCA generation |
| 5 Drishti sanitization layer | Outputs `safeCategory, safeMessage, retryLogic, ticketFlags` |
| 6 CQRS Resolution Engine | Builds customer message; applies MB business rules, cool-off periods, account rules, channel rules |
| 7 Ticket Orchestrator | If needed: creates CRM ticket, creates ServiceNow ticket, sends reference ID to user |
| 8 Response to customer | App shows cause, next step, retry instructions, ticket confirmation (if applicable) |

### 11.3 Case flows (R-05)

```mermaid
flowchart TD
    Q["Customer error / query arrives (MB/NB)<br/>errorCode · correlationId · module · timestamp · metadata"]
    G["CQRS Gateway<br/>validate · fraud/throttle · rate limits · normalise · route"]
    I{"Intent Detection<br/>functional? technical? known pattern?"}
    A["Case A — Functional<br/>balance insufficient · daily limit · memo pad · KYC not done<br/>→ customer-friendly message with clear steps<br/>(no RCA, no logs)"]
    B["Case B — Known technical<br/>known partner-bank timeout · known 503 upstream · known degradation<br/>→ predefined guidance · estimated recovery time · optional retry-after"]
    C["Case C — Unknown technical<br/>1 check fingerprint · 2 check frequency · 3 check service health ·<br/>4 check partner-bank SLA · 5 check correlation anomalies"]
    CR{"RCA needed?"}
    SR["Call sanitized RCA provider<br/>GET /cqr/safe-rca?correlationId=X"]
    FB["Fallback safe messaging"]
    D["Case D — RCA says Technical Severity High<br/>partner-bank outage · MB/NB core degradation · system instability · K8s crashloop incident<br/>→ customer-safe message · trigger ticket · return reference"]
    RC["Response Composer (safe language layer)<br/>customer-friendly business reason · next best action · retry guidance · ticket confirmation"]
    T["Ticketing (CRM + ServiceNow)"]
    OUT["Final output to customer"]

    Q --> G --> I
    I -->|functional| A --> RC
    I -->|known technical| B --> RC
    I -->|unknown technical| C --> CR
    CR -->|yes| SR
    CR -->|no| FB --> RC
    SR -->|severity normal| RC
    SR -->|severity high| D --> T --> RC
    RC --> OUT
```

Example final outputs: Functional — "Your balance is insufficient for this transaction." Technical (retry) — "Our systems are experiencing delays. Please retry after a few minutes." Technical (ticket issued) — "We're creating a support ticket for your issue. We'll notify you once resolved."

### 11.4 Resolution decision tree (R-01 step 5)

| Type | Action |
|---|---|
| Functional issue | Explain clearly what went wrong; provide the fix (add funds, update KYC, wait for cooling period, correct UPI handle) |
| Technical issue (unknown / severe) | Auto-raise CRM + ServiceNow ticket; return reference |
| Intermittent | Ask the customer to retry with specific steps and a retry-after window |
| System down | Show "Incident ongoing" banner; suppress duplicate tickets; auto SNOW critical alert |

### 11.5 Agentic flow (R-09, "Prospective flow — CQR agentic flow")

Understand (intent, channel, issue date, issue type) → Plan (choose next best tool/agent) → Act (fetch history, transactions, evidence — sanitised) → Verify (completeness, policy, confidence) → Resolve (draft resolution) → *Need further investigation?* → Raise CRM ticket → Learn / Log (outcome, audit trail, dashboard).

### 11.6 Async and degraded paths

- **Async RCA:** if the sanitised RCA is not available within the sync budget, CQRS returns `202` with a provisional safe message ("We're checking this for you") and completes via push notification / polling of `GET /v1/cqrs/q/resolutions/{id}`.
- **Drishti unavailable:** category-level generic message; ticket decision falls back to frequency + health summaries; incident raised internally.
- **CRM/SNOW unavailable:** customer receives a provisional reference (`CQR-…`) from the outbox; real IDs are back-filled and notified.
- **Kill switch:** CQRS responds with the standard app error and complaint link.

---

## 12. RCA trigger model (cost gate)

### 12.1 Trigger flow (R-04)

```mermaid
flowchart TD
    E["Customer query (MB/NB error event)"]
    F{"Is this a functional error?<br/>(balance, KYC, limit, memo, etc.)"}
    NF["NO RCA — send functional guidance"]
    FP{"Check error fingerprint in summary tables<br/>(error_summary, fingerprint_summary)"}
    KN["NO RCA — use known resolution pattern"]
    FR{"Check failure frequency > threshold?<br/>(e.g., same error 5+ times in 2 min)"}
    ISO["NO RCA — treat as isolated technical fail → retry guidance"]
    SH{"Check service health / partner bank health<br/>(kubernetes_status, partner_bank_status tables)"}
    RN["RCA REQUIRED<br/>(unknown fingerprint + frequency)"]
    RH["RCA REQUIRED (Severity HIGH)<br/>→ analyze logs → generate customer-safe reason →<br/>trigger ticket (CRM/SNOW) if needed"]
    END1(["END"])

    E --> F
    F -->|Yes| NF --> END1
    F -->|No| FP
    FP -->|"Exists & known"| KN --> END1
    FP -->|Unknown| FR
    FR -->|No| ISO --> END1
    FR -->|Yes| SH
    SH -->|Healthy| RN
    SH -->|"Not healthy"| RH
```

### 12.2 RCA runs if ANY condition is TRUE (R-04)

| ID | Condition | Signal source |
|---|---|---|
| C1 | Technical unknown error (error is technical, not functional — balance issues, memo pad, daily limits → no RCA) | Intent decision |
| C2 | No fingerprint exists (error fingerprint not found; dynamic error) | `fingerprint_summary` |
| C3 | Failure count threshold passed (same fingerprint repeated > 5 times in 2 minutes) | Redis sliding window / `error_summary` |
| C4 | Partner bank instability (partner bank SLA tables) | `partner_bank_status` |
| C5 | Kubernetes / internal service instability (workload health) | `kubernetes_status` / `service_health_summary` (sanitised flags) |
| C6 | Correlation anomalies (correlation ID appears in unstable flows; repeated failures in a single transaction) | `correlation_lookup` |
| C7 | Customer forces RCA (customer manually requests support — rare but valid) | Request flag |

Also: anomaly detection signals deviation (traffic anomalies, error-rate anomalies, latency spikes) from Drishti summaries is treated as C5/C6 evidence.

### 12.3 RCA does NOT run when (R-04)

| ID | Condition |
|---|---|
| F1 | Functional / business error |
| F2 | Known fingerprint with known resolution |
| F3 | Low frequency (single isolated technical failure) |
| F4 | Stable partner bank |
| F5 | Stable internal services |
| F6 | No anomalies detected |
| F7 | Cached RCA result available (duplicate) |

Additional suppressors: rule-based retry condition applies; MB backend marks the error as "user-mistake"; cooling/KYC/memo/daily-limit issues.

### 12.4 Cost impact (FACT R-04)

Running RCA only on these triggers reduces BigQuery/Logging cost by **80–95 %**, consistent with Google BigQuery cost-optimisation guidance (partitioning + clustering), Cloud Logging routing & exclusion documentation and GKE logging cost-reduction case studies. Thresholds (`5 in 2 min`) are configuration, tuned per module in Phase 1.

---

## 13. Data architecture

### 13.1 Data sources integrated (via Drishti unless stated)

| Source | Content | CQRS access |
|---|---|---|
| BigQuery — **Transaction logs** | customer UI → backend API calls; all transactions; request/response; errors and status | Summary tables only |
| BigQuery — **Interface logs** | outward calls MB → 65+ services; partner-bank calls; all request/response; error logs | Summary tables only |
| GCP Cloud Logging | application logs, nginx/LB logs, system logs, audit logs; error spikes (5xx/4xx) | Never (Drishti on demand) |
| Kubernetes (GKE) | pod health, CrashLoopBackOff, replica skew, rollout health, deployment status, scaling metrics | Sanitised health flags via summary |
| Common Service logs (MB & NB) | shared service logs, API calls, errors and performance | Summary tables only |
| Drishti runbooks + knowledge base | semantic search + embeddings | Sanitised chunks |
| MB/NB business rules DB | cooling periods, limits, account & transaction rules, module rules, error → functional mapping, next-best-action rules | Direct (rules client) |
| CRM / ServiceNow | ticket status | Adapters |

### 13.2 Log Optimization Architecture for CQRS (7 stages, R-07)

```mermaid
flowchart LR
    subgraph S1["1 Log Sources (raw, high volume)<br/>5.5 Cr customers · 65+ services"]
        A["Application logs (Cloud Logging)<br/>microservices · error · nginx/LB · system · audit"]
        B["Transaction logs (BigQuery)<br/>UI→backend API · all txns · req/resp · errors"]
        C["Interface logs (BigQuery)<br/>outward calls · partner bank · req/resp · errors"]
        D["Kubernetes (GKE) workload & events<br/>pod logs · cluster events · deployment status · metrics · CrashLoopBackOff"]
        E["Common Services logs (MB & NB)"]
    end
    subgraph S2["2 Log Routing & Filtering (reduce ingestion cost)"]
        R["Cloud Logging Router"]
        EX["Exclusion filters (drop noisy logs):<br/>health checks · liveness/readiness · debug/verbose ·<br/>repeated warnings · static content · non-essential endpoints"]
        IN["Inclusion filters (keep important logs):<br/>4xx/5xx errors · specific services/modules · logs with correlation ID ·<br/>security & audit · business-critical APIs · transaction failures"]
        R --> EX & IN
    end
    subgraph S3["3 Storage & Ingestion (cost optimised, multi-destination sinks)"]
        BQ[("BigQuery (raw & filtered)<br/>partitioned by date · clustered by service, error code, correlation ID ·<br/>retention 30 days hot")]
        GCS[("Cloud Storage (long-term archive)<br/>compressed · 90+ days · audit & compliance")]
        PS["Pub/Sub (real-time stream)<br/>triggers for critical errors · near-real-time processing"]
    end
    subgraph S4["4 Pre-aggregation & Processing (batch + streaming, Dataflow / Cloud Run)"]
        P1["Parse & normalise → enrich (module, customer, error code) →<br/>deduplicate & fingerprint → aggregate 1–5 min windows →<br/>correlate with K8s & service health → structured summaries"]
        OT["Output tables (BigQuery):<br/>error_summary · error_fingerprint · module_failure_rollup ·<br/>partner_bank_status · service_health_summary · correlation_lookup"]
        P1 --> OT
    end
    subgraph S5["5 CQRS Data Layer (summary & knowledge)"]
        ST["CQRS summary tables (optimised for query):<br/>recent error summaries · error patterns & frequency ·<br/>customer impact metrics · service health indicators · partner bank status"]
        VDB[("Vector DB (embeddings):<br/>error · runbook · KB · similar-issue search · resolution patterns")]
        BR[("Business Rules DB (MB/NB functional rules)")]
    end
    subgraph S6["6 CQRS AI Engine (RCA & resolution)"]
        AGT["Autonomous Agent (ReAct):<br/>check intent · query summary tables · fetch patterns (Vector DB) ·<br/>check service health · analyse root cause · generate customer-friendly explanation ·<br/>decide next best action · trigger ticket (if required)"]
        SRG["Safe Response Generation:<br/>no internal service names · no stack traces · no infra details ·<br/>customer-friendly language · retry guidance · ticket reference"]
    end
    subgraph S7["7 Outcomes"]
        CU["Customer (MB/NB app): instant resolution · clear guidance ·<br/>next steps / retry advice · ticket confirmation · better experience"]
        TK["Ticketing: CRM (create/update, consent, status) ·<br/>ServiceNow (incidents, technical tracking, status updates)"]
        OI["Operations insights: failure trends · recurring issues ·<br/>partner-bank performance · system-health dashboards · proactive alerts"]
    end
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

**Key cost-optimisation strategies (FACT R-07):**

| Strategy | Effect |
|---|---|
| Log exclusion filters | 50–60 % reduction in ingestion cost (40–60 % in the resolution poster) |
| Partitioning + clustering | 80–95 % reduction in query cost |
| Pre-aggregated tables | Query KBs instead of TBs; query summaries, not raw logs |
| Sampling & caching | Query logs only when needed; TTL cache; reads/min limiter (Drishti) |
| On-demand RCA | Only for technical / unknown errors (§12) |
| Retention management | Hot 30 days (BigQuery); archive 90+ days (Cloud Storage) |
| Monitor & alerts | Track logging costs, set budget alerts; `MAX_BYTES_BILLED` guardrail per query |
| Incremental roll-ups | 15-minute heartbeat; only aggregate significant failures |

### 13.3 Data stores owned by CQRS

| Store | Technology | Holds | Does not hold |
|---|---|---|---|
| Operational DB | Cloud SQL PostgreSQL (HA, regional) | resolution requests/results (masked), summaries (T-2 read models), tickets & events, templates, catalogue, rules snapshots, feedback, audit, HITL queue | raw logs, stack traces, internal RCA |
| Cache | Memorystore Redis (cluster) | rate-limit buckets, frequency windows, RCA cache by fingerprint/correlation, resolution cache, banner state, rules cache | PII beyond masked identifiers |
| Vector | pgvector (same Cloud SQL; OPTION Milvus/Weaviate) | embeddings of safe reasons, patterns, mappings, runbook chunks, KB | raw text of logs |
| Analytics | BigQuery `cqrs_summary` dataset | summary/output tables (T-3), anonymised resolution analytics | customer PII (tokenised IDs only) |
| Events | Pub/Sub | async jobs and domain events (§14.5) | — |
| Archive | Cloud Storage | audit exports (compressed, encrypted) | — |

### 13.4 Data classification and residency

| Class | Examples | Handling |
|---|---|---|
| Customer PII | name, mobile, account, PAN/card | Never ingested by CQRS beyond tokenised customer ID; masked at the gateway; not logged |
| Transaction identifiers | transaction ID, RRN, correlation ID | Stored (needed for tickets); encrypted at rest; access by RBAC |
| Safe RCA artefacts | category, message, retry advice | Stored; low sensitivity |
| Internal technical detail | stack traces, infra, service names | **Never present in CQRS**; sanitizer enforces |
| Audit | decisions, templates, model/prompt versions | 180 days online, archive per policy; India residency (asia-south1/asia-south2) |

### 13.5 Retention

| Data | Retention |
|---|---|
| Resolution requests/results | 90 days hot, 1 year archive (configurable by Compliance) |
| Tickets & events | Lifecycle of case + 1 year; CRM/SNOW remain systems of record |
| Redis caches | RCA cache 10–30 min TTL; frequency windows 2–10 min; rate limits 1 min |
| Audit logs | 180 days online (CERT-In), archive per records policy |
| BigQuery raw logs (Drishti) | 30 days hot; Cloud Storage 90+ days |

---

## 14. Integration architecture

### 14.1 Drishti Safe API (sanitised RCA contract)

**Request** `POST /api/drishti/safe-rules/resolve`

```json
{
  "correlationId": "c0a8-…",
  "errorCode": "FT-009",
  "transactionId": "TXN…",
  "module": "NEFT",
  "channel": "MB",
  "timestamp": "2026-10-22T09:30:12Z",
  "metadata": { "appVersion": "12.4.1", "deviceClass": "android" }
}
```

**Response — Safe RCA Object (the only artefact that crosses the boundary)**

```json
{
  "category": "FUNCTIONAL_ERROR | SYSTEM_UNSTABLE | SYSTEM_UNAVAILABLE | KNOWN_TECHNICAL | UNKNOWN_TECHNICAL",
  "safeReasonCode": "PARTNER_BANK_SLOW",
  "customerMessage": "We are facing delays in processing transactions",
  "retryAdvice": "Try again after a few minutes",
  "shouldRetry": true,
  "retryAfterSeconds": 300,
  "ticketRequired": true,
  "severity": "NORMAL | HIGH",
  "impactLevel": "LOW | MEDIUM | HIGH",
  "estimatedRecoveryMinutes": 30,
  "ticketPayload": { "crm": { "...": "safe fields" }, "snow": { "...": "safe fields" } },
  "rcaRef": "drishti-rca-id (opaque; engineers pivot with this)",
  "sanitizerVersion": "1.4.0",
  "cacheable": true,
  "ttlSeconds": 900
}
```

Examples from the source (FACT R-02): `{"category":"FUNCTIONAL_ERROR","customerMessage":"Your balance is insufficient","retryAdvice":"Please try after adding funds","ticketRequired":false,"shouldRetry":false}` and `{"category":"SYSTEM_UNSTABLE","customerMessage":"We are facing delays in processing transactions","retryAdvice":"Try again after a few minutes","ticketRequired":true,"ticketPayload":{"crm":{…},"snow":{…}}}`; sanitizer example `{"category":"SYSTEM_UNAVAILABLE","customerMessage":"We're experiencing delays in processing your request.","retryAdvice":"Please try again after a few minutes.","shouldRetry":true,"ticketRequired":true}`.

**Read endpoint** `GET /cqr/safe-rca?correlationId=X` returns the cached/async Safe RCA Object (follows the read-model separation). Full schemas, status codes and SLAs in the LLD §5.3.

**Internal Drishti categories** (FACT R-01) that the sanitizer maps: DATABASE, TIMEOUT, AUTH, NULL_POINTER, DOWNSTREAM_DEPENDENCY, CONFIG (plus deployment/LB/runtime causes) → customer-safe categories and messages (Appendix A).

### 14.2 CRM integration

| Aspect | Design |
|---|---|
| Operations | create customer ticket; update status; link transaction ID; customer notification trigger; consent capture reference |
| Pattern | async via Pub/Sub worker; idempotency key = `correlationId`; dedup against open ticket for same customer + fingerprint |
| Payload | customer token-resolved ID (by CRM), module, safe summary, correlation ID, transaction ID, category, impact, SNOW reference (when created) |
| Status sync | CRM ↔ ServiceNow bi-directional (existing integration) ; CQRS subscribes to status webhooks/polls for customer updates |

### 14.3 ServiceNow integration

| Aspect | Design |
|---|---|
| Operations | create incident (technical), assign to support team by module/category, track technical resolution, sync status with CRM, update customer |
| Pattern | async worker; idempotent by correlation ID; incident severity from Safe RCA `severity/impactLevel`; **system-wide outage** → critical alert/incident; subsequent customer tickets link to the parent incident |
| Payload | sanitised RCA, impact level, category, correlation ID, CRM ticket reference, `rcaRef` (opaque, for engineers to pivot in Drishti) |

### 14.4 MB/NB backends and Common Services

Business rules (cooling periods, limits, memos, KYC status), customer context (recent failures, device), module status flags. Called via the existing API gateway with service identity (mTLS, workload identity).

### 14.5 Event model (Pub/Sub)

| Topic | Producer | Consumers | Purpose |
|---|---|---|---|
| `cqrs.resolution.requested.v1` | intake | analytics, learning | Request received (masked) |
| `cqrs.resolution.completed.v1` | resolution | learning, projections, analytics | Outcome, category, template, latency |
| `cqrs.ticket.requested.v1` | resolution (outbox) | ticket workers | Create CRM/SNOW |
| `cqrs.ticket.updated.v1` | ticket workers | notifications, projections | Status changes |
| `cqrs.feedback.received.v1` | command API | learning | Customer feedback |
| `cqrs.banner.changed.v1` | admin / outage detector | gateway, SDK config | Outage banner state |
| `drishti.rca.sanitized.v1` | Drishti safe API | CQRS cache warmers | Proactive cache of trending safe RCAs |
| `cqrs.audit.v1` | all services | audit sink (BigQuery/GCS) | Immutable audit |

### 14.6 Integration patterns

Sync for the customer-facing read path with strict time budgets; async for all writes (tickets, feedback, learning); circuit breakers per dependency; bulkheads per module; idempotency keys on every command; schema registry for Pub/Sub; contract tests (consumer-driven) for CRM, SNOW and Drishti Safe API.

---

## 15. Security architecture

### 15.1 Trust zones and boundaries

```mermaid
flowchart LR
    subgraph Z0["Zone 0 — Customer device"]
        D["MB / NB app"]
    end
    subgraph Z1["Zone 1 — Existing edge"]
        E["GLB · WAF · NGINX · ALB · Istio ingress"]
    end
    subgraph Z2["Zone 2 — CQRS (customer-facing, sanitised data only)"]
        G["cqrs-gateway"] --> S["CQRS services"]
    end
    subgraph Z3["Zone 3 — Safe Abstraction Layer (trust boundary)"]
        SAL["drishti-safe-api (sanitizer)"]
    end
    subgraph Z4["Zone 4 — Internal Drishti & raw telemetry"]
        DR["Drishti RCA · BigQuery raw · Cloud Logging · GKE signals"]
    end
    subgraph Z5["Zone 5 — Enterprise systems"]
        CRM["CRM"]
        SN["ServiceNow"]
        CS["Common Services"]
    end
    D -->|"TLS 1.2+, channel JWT"| E -->|"mTLS (mesh)"| G
    S -->|"mTLS, schema-enforced, safe object only"| SAL -->|"internal mTLS"| DR
    S -->|"mTLS, service identity"| CS
    S -->|"outbound via egress gateway, OAuth client creds"| CRM & SN
```

### 15.2 Controls

| Domain | Control |
|---|---|
| Authentication | Channel session JWT validated at `cqrs-gateway` (issuer, audience, expiry, device binding); CQRS never re-authenticates customers (reuses the live RBI-compliant app session); service-to-service mTLS via ASM/Istio; workload identity for GCP APIs |
| Authorisation | Customer can only query own correlation/transaction IDs (ownership check via customer context); RBAC for admin/HITL (viewer, operator, approver, admin); OPA policies for tool access (customer plane cannot call any raw-log tool) |
| Data protection | PII masking at ingress; field-level encryption for transaction identifiers; CMEK for Cloud SQL/BigQuery/GCS; TLS everywhere; secrets in Secret Manager; no PAN ever (PCI scope minimisation) |
| Rate limiting & abuse | Per-customer, per-device, per-module and global token buckets; burst protection during outages (collapse to banner); fraud guard rules; CAPTCHA/step-up delegated to app for anomalous patterns |
| Leak prevention | Sanitizer schema + forbidden-term list at boundary; second forbidden-term validator at `cqrs-explain` output; DLP scan of ticket payloads; automated leak tests in CI (§21.4) |
| LLM security | Prompt registry (versioned, reviewed); no raw logs or internal text in prompts; tool outputs are structured, not free text; output schema validation; prompt-injection filters on customer free text; LLM cannot call write tools (DD-06) |
| Audit | Immutable audit events for every decision, sanitisation, ticket, admin change (who/what/when/why) with correlation ID |
| Network | Private GKE, NetworkPolicies per namespace, egress gateway allow-list (CRM, SNOW, Vertex AI), no public IPs |
| Supply chain | Signed images, SBOM, vulnerability scanning, admission control (Binary Authorization) |
| Secrets & keys | Rotation ≤ 90 days; KMS-backed; no secrets in config maps |

### 15.3 Threat model summary (STRIDE)

| Threat | Example | Mitigation |
|---|---|---|
| Spoofing | Forged customer token | JWT validation, device binding, mTLS |
| Tampering | Modified correlation ID to read another customer's issue | Ownership check, signed IDs, audit |
| Repudiation | Dispute over what the agent told the customer | Immutable audit with template/model versions |
| Information disclosure | Internal RCA leaks via message or ticket | Sanitizer fail-closed, forbidden terms, DLP, leak tests, separate zones |
| Denial of service | Failure storm during outage | Banner collapse, rate limits, cache, async |
| Elevation of privilege | LLM induced to create tickets or call internal tools | LLM proposes only; policy-gated tools; HITL |

---

## 16. Privacy and compliance

| Requirement | Design response |
|---|---|
| DPDP Act 2023 / Rules 2025 — purpose limitation, data minimisation, consent, rights | CQRS processes only data required for resolving the customer's own issue; consent captured before CRM case creation where required; retention limits; access logs; data principal requests via existing bank processes |
| RBI Digital Payment Security Controls | No change to payment auth; CQRS is read-only to payment systems in v1; secure channel integration |
| RBI IT Governance / Outsourcing | Managed services within GCP India regions; LLM via Vertex AI in-region; vendor controls in bank's register; BCP/DR (§17.4) |
| CERT-In Directions | 180-day log retention for CQRS audit/security logs within India; incident reporting via SOC |
| PCI DSS | No PAN/CVV in CQRS; card module uses tokenised references only |
| RBI FREE-AI / responsible AI | Explainable decisions (deterministic trace), human oversight (HITL, kill switch), fairness monitoring of outcomes by segment, customer can always reach a human ("Raise a complaint") |
| Compliance statements from source (FACT R-03) | No raw logs processed by CQRS; all internal details removed; fully customer-safe |

---

## 17. Non-functional architecture

### 17.1 Scalability (FACT R-03 + design)

- Stateless services; horizontal autoscaling (HPA on RPS/CPU/latency); Redis for session/cache; **high QPS (100k+/s)** design target for the Query plane; async job processing for writes.
- CQRS must be **thin, stateless, API-driven, ultra-fast, highly cached, GCP-optimised, retain zero customer logs, and support high concurrency**; Drishti is heavy, log-intensive and analytical — suitable for the backend, not for the customer API. Therefore CQRS sits in front, Drishti sits behind, CQRS uses sanitised outputs only.
- Capacity model (ASSUMPTION, Phase 0 to validate): 1.5 crore logins/day; failure + help-tap rate 1–3 % → 1.5–4.5 lakh resolutions/day baseline; outage bursts up to 100k rps absorbed by banner + cache; ~70 % of requests terminate at functional/known paths with no RCA.

### 17.2 Performance budgets (P95)

| Hop | Budget |
|---|---|
| Edge + gateway (auth, limits, masking) | 60 ms |
| Intake + intent (catalogue, rules cache, fingerprint lookup) | 150 ms |
| Resolution (rules, knowledge search) | 300 ms |
| RCA gate | 20 ms |
| Safe RCA (Drishti, sync) | 2.5 s (else async) |
| Explain (template) / (LLM paraphrase) | 50 ms / 1.2 s |
| Ticket creation | async; reference returned provisional ≤ 200 ms |
| **Total** | functional ≤ 1.5 s; known technical ≤ 2.5 s; with RCA ≤ 6 s; with ticket ≤ 8 s |

### 17.3 Availability and resilience

- 99.95 % Query plane; multi-zone GKE; PodDisruptionBudgets; regional Cloud SQL HA; Redis cluster.
- Circuit breakers and timeouts per dependency; bulkheads per module; graceful degradation ladder: full → no-LLM (templates) → no-RCA (category messages) → banner-only → kill switch.
- Backpressure: queue depth-based shedding on Command plane; Query plane never blocks on writes.

### 17.4 Disaster recovery

- Active-passive across **asia-south1 (Mumbai)** and **asia-south2 (Delhi)**; Cloud SQL cross-region replica; Redis warm standby (cache can be cold); Pub/Sub is global; BigQuery datasets in India multi-region where available or dual-region replication; RPO ≤ 5 min, RTO ≤ 30 min; semi-annual DR drills.

---

## 18. Observability and operations

| Area | Design |
|---|---|
| Tracing | OpenTelemetry; trace ID bound to correlation ID; spans per hop including Drishti safe call (sanitised attributes only) |
| Metrics | RPS, latency per hop, cache hit ratio, RCA trigger rate by condition (C1–C7), suppression rate (F1–F7), ticket creation rate, dedup rate, sanitizer rejections, forbidden-term blocks, LLM usage/tokens, BigQuery bytes billed (Drishti-side, exported), cost per resolution |
| SLOs | Availability 99.95 %; P95 budgets (§17.2); leak incidents = 0; ticket accuracy ≥ 95 % |
| Alerts | SLO burn-rate alerts; sanitizer failure spikes; leak detector hits; CRM/SNOW DLQ growth; budget thresholds; outage detector (failure spike across modules) → propose banner (HITL confirm or auto after threshold) |
| Dashboards | Customer outcomes; Operations insights (failure trends, recurring issues, partner-bank performance, system-health, proactive alerts); cost; HITL queue |
| Runbooks | Banner activation, kill switch, sanitizer failure, CRM/SNOW outage, Drishti outage, budget exceeded, template rollback (LLD §17) |

---

## 19. Deployment architecture

### 19.1 Topology

```mermaid
flowchart TB
    subgraph REG1["GCP region asia-south1 (primary)"]
        subgraph GKE1["GKE (private, multi-zone, ASM)"]
            NS1["ns: cqrs — gateway, intake, intent, resolution, rca-gate, explain, ticket, knowledge, rules, learning, projections, admin, model-gateway"]
            NS2["ns: drishti — safe-api (sanitizer), rca-engine (existing)"]
        end
        SQL1[("Cloud SQL PG + pgvector (HA)")]
        RD1[("Memorystore Redis")]
        BQ1[("BigQuery")]
        PS1["Pub/Sub"]
        VX1["Vertex AI"]
    end
    subgraph REG2["GCP region asia-south2 (DR)"]
        GKE2["GKE standby (scaled to minimum)"]
        SQL2[("Cloud SQL replica")]
        RD2[("Redis standby")]
    end
    EDGE["Existing edge chain<br/>GLB → WAF → NGINX → ALB → Istio ingress"]
    EDGE --> GKE1
    EDGE -.->|failover| GKE2
    NS1 --> SQL1 & RD1 & BQ1 & PS1 & VX1
    SQL1 -.->|replication| SQL2
```

### 19.2 Infrastructure (FACT R-03)

| CQRS | Drishti |
|---|---|
| GKE (GCP Kubernetes); API Gateway (existing edge + `cqrs-gateway`); Pub/Sub for async tasks; Redis; PostgreSQL for customer-safe results; Vector DB (pgvector / Weaviate); CRM/SNOW integration workers | GKE; dedicated BigQuery datasets; Cloud Logging direct integration; embeddings pipeline; error fingerprint engine; runbook ingestion; RCA engine (multi-agent ReAct) |

### 19.3 Environments and release

Dev → SIT → UAT (with CRM/SNOW sandboxes and Drishti safe-API stub) → Pre-prod (shadow traffic) → Prod. GitOps (Argo CD), canary via Istio weights, feature flags per module and per channel, kill switch (global and per module), versioned templates/prompts with instant rollback. Phase rollout by module (UPI first), then by customer cohort percentage.

---

## 20. Cost model and optimisation

| Cost driver | Control (FACT R-01/R-07 + design) |
|---|---|
| Cloud Logging (most expensive) | Exclusion filters (health checks, liveness/readiness, debug, repeated warnings, static content, non-essential endpoints); inclusion filters for 4xx/5xx, correlation-ID logs, security/audit, business-critical APIs, transaction failures; Drishti TTL cache; reads/min limiter; sampling instead of full ingestion; queries only on demand |
| BigQuery | Billing export and cost tables; partitioning by date; clustering by service, error code, correlation ID; `MAX_BYTES_BILLED` guardrail; windowed queries; incremental 15-minute roll-ups; query summaries not raw logs; hot 30 days |
| Storage | Never put logs in Postgres (TB → PB); Postgres = summaries + RCA outputs + tickets; BQ = raw logs; Vector DB = embeddings only; Cloud Storage archive 90+ days compressed |
| Compute | CQRS CPU minimal (thin services, cache-first); HPA with sensible minimums; Drishti does heavy lifting |
| LLM | Template-first; LLM only for free-text/paraphrase; token budgets; prompt caching; small model for classification |
| Tickets | Dedup and outage collapse avoid ticket storms |
| Governance | Budget alerts per project/dataset; monthly FinOps review; cost per resolution KPI |

Expected: 80–95 % lower RCA query cost vs always-on; 50–60 % lower log ingestion; Vector DB sized in GBs.

---

## 21. AI governance and human-in-the-loop

### 21.1 LLM usage boundaries

| Allowed | Not allowed |
|---|---|
| Intent classification of free text (constrained output) | Deciding financial truth or RCA category from free text |
| Paraphrasing approved templates; localisation assistance | Generating messages outside templates for technical categories |
| Summarising sanitised, structured tool outputs | Receiving raw logs, stack traces, infra detail, internal RCA |
| Proposing a ticket | Creating a ticket or calling any write tool |

### 21.2 Model and prompt governance

Model Gateway (provider abstraction, in-region), prompt registry with versioning and approval, evaluation gates before release (accuracy on golden dataset, leak rate 0, refusal behaviour, latency), model cards and AI inventory entry, periodic red-teaming (prompt injection via error messages and free text).

### 21.3 HITL

Ticket verification queue (low confidence / high impact), template and mapping approval, unknown → known pattern promotion approval, banner confirmation, kill switch. Named approvers with SLAs; all actions audited.

### 21.4 Leak testing

CI gate: run the forbidden-term and pattern detector (service names from the service registry, namespaces, pod regexes, stack-trace signatures, SQL keywords, file paths, internal hostnames) against every template, every sanitizer fixture and a sampled set of production responses daily. Any hit blocks release / pages on-call.

### 21.5 Continuous learning (FACT R-01)

Feedback loop + runbook RAG + Drishti embeddings: outcomes, feedback and fingerprints update patterns; promotions reviewed by HITL; evaluation dataset refreshed; Drishti receives anonymised customer-impact metrics.

---

## 22. Risks and mitigations

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| R1 | Internal detail leaks to customer | Regulatory, reputational | Fail-closed sanitizer, dual validators, DLP, leak tests, zones |
| R2 | Drishti latency/outage | Degraded explanations | Gate + caches + category fallbacks + async |
| R3 | Ticket storms during outage | CRM/SNOW overload | Banner collapse, dedup, parent incident linking |
| R4 | Wrong classification (functional vs technical) | Customer confusion | Deterministic catalogue first, confidence thresholds, HITL, feedback loop |
| R5 | Cost overrun on BigQuery/Logging | Budget | Trigger gate, guardrails, budget alerts, FinOps review |
| R6 | LLM hallucination | Wrong advice | Template-first, schema validation, no free generation for technical categories |
| R7 | Abuse / scripted traffic | Cost, DoS | Rate limits, fraud guard, device binding |
| R8 | Correlation ID missing from legacy flows | RCA impossible | Mandatory at SDK; backend propagation audit in Phase 0 |
| R9 | Business-rule drift between MB/NB and CQRS | Wrong functional guidance | Rules fetched from source of truth; versioned snapshots |
| R10 | Ownership ambiguity of sanitizer | Gaps at boundary | Joint ownership, schema contract tests, change control |

---

## 23. Assumptions, dependencies and open questions

**Assumptions (to validate in Phase 0):** 100k rps peak sizing; correlation ID propagated end-to-end across 65+ services; Drishti can expose a Safe API with ≤ 2.5 s P95 for trigger-gated calls; CRM and ServiceNow APIs support idempotent creation and status webhooks; business-rule services expose read APIs; Vertex AI available in asia-south1 with required models.

**Dependencies:** Drishti team (Safe API, fingerprints, summary tables); MB/NB app teams (SDK integration, failure-event hooks, consent UI); CRM & ServiceNow owners (adapters, categories, assignment groups); Security (reviews, DLP rules); Compliance/DPO (retention, consent); FinOps (budgets).

**Open questions:** final taxonomy of safe categories and message catalogue sign-off; thresholds per module (default 5 failures/2 min); HITL staffing and SLAs; languages for v1 beyond English/Hindi; whether NLI journey can reuse the catalogue without customer context; SLA for partner-bank status feeds.

---

## 24. Phased rollout (capability-based)

| Phase | Scope | Exit criteria |
|---|---|---|
| 0 — Foundation | Correlation-ID audit; error catalogue & safe-message catalogue v1; Safe API contract + stub; summary tables; gateway, intake, intent, explain (templates only); SDK in MB for UPI; HITL console skeleton | Leak tests green; P95 budgets met in pre-prod; catalogue approved |
| 1 — Functional + known technical | Business-rules client; fingerprint lookups; known-technical guidance; banner; feedback; NB SDK | ≥ 70 % functional self-resolution in pilot cohort; 0 leaks |
| 2 — Sanitised RCA + ticketing | RCA gate; Drishti Safe API live; CRM + SNOW orchestration with HITL; async path; dedup | Ticket accuracy ≥ 95 %; RCA cost within budget |
| 3 — Learning + scale-out | Learning service; pattern promotion; multilingual; all modules; DR drill; Operations insights | SLOs met at full traffic; DR RTO/RPO proven |
| Roadmap | NLI journey; Variant 2 (Admin Portal persona); corrective actions via Action Registry; more channels | — |

---

## 25. Traceability matrix (requirements → components)

| Requirement | Components | Section |
|---|---|---|
| FR-01, FR-02 | SDK, cqrs-gateway, cqrs-intake | 10.1–10.3 |
| FR-03 | cqrs-intent, cqrs-rules, summary tables | 10.4 |
| FR-04, FR-05 | cqrs-resolution, cqrs-explain | 10.5, 10.9 |
| FR-06 | cqrs-rca-gate | 10.6, 12 |
| FR-07 | Safe RCA client, drishti-safe-api | 10.7, 10.8, 14.1 |
| FR-08 | cqrs-explain, validators | 10.9, 15.2 |
| FR-09–FR-12 | cqrs-ticket, CRM/SNOW adapters, banner | 10.11, 14.2–14.3 |
| FR-13, FR-14 | cqrs-learning, cqrs-knowledge | 10.12–10.13 |
| FR-15, FR-16, FR-18 | cqrs-admin, HITL | 10.14, 21.3 |
| FR-17 | templates/localisation | 10.9 |
| NFR-01–NFR-04 | stateless services, Redis, HPA, async | 17 |
| NFR-05, NFR-06 | security zones, sanitizer, residency | 15, 16 |
| NFR-07 | cost controls | 13.2, 20 |
| NFR-08 | observability | 18 |
| NFR-09 | DR topology | 17.4, 19 |
| NFR-10, NFR-11 | audit, decision trace | 15.2, 21 |

---

## Appendix A — Customer-safe message catalogue (v1 seed)

| Safe category / reason code | Customer message | Retry advice | Ticket |
|---|---|---|---|
| FUNCTIONAL_ERROR / INSUFFICIENT_BALANCE | "Your balance is insufficient for this transaction." | "Please try after adding funds." | No |
| FUNCTIONAL_ERROR / INVALID_UPI_HANDLE | "The UPI ID entered is invalid." | "Please check the UPI ID and try again." | No |
| FUNCTIONAL_ERROR / DAILY_LIMIT | "This transaction exceeds your daily limit." | "You can try again tomorrow or reduce the amount." | No |
| FUNCTIONAL_ERROR / COOLING_PERIOD | "Payments to this new beneficiary are limited for a short period after adding." | "Please try after the cooling period ends." | No |
| FUNCTIONAL_ERROR / STANDING_INSTRUCTION_LIMIT | "Standing instructions are blocked due to a limit." | "Please review your limits or contact us." | No |
| FUNCTIONAL_ERROR / KYC_PENDING | "Your KYC update is pending." | "Please complete KYC to continue." | No |
| FUNCTIONAL_ERROR / ACCOUNT_MEMO | "This transaction cannot be completed on your account right now." | "Please contact us for assistance." | Optional (CRM) |
| KNOWN_TECHNICAL / PARTNER_BANK_SLOW | "The partner bank is taking longer than expected to respond." | "You may retry after a few minutes." | No |
| KNOWN_TECHNICAL / PARTNER_BANK_UNAVAILABLE | "Bank is not responding right now." / "Unable to reach partner bank." | "Please try again later." | If persists |
| SYSTEM_UNSTABLE / HEAVY_TRAFFIC | "We're experiencing heavy traffic on our system." | "Please wait a moment and retry." | If repeated |
| SYSTEM_UNSTABLE / PROCESSING_DELAY | "We are facing delays in processing transactions." | "Try again after a few minutes." | Yes |
| SYSTEM_UNAVAILABLE / INTERNAL_ISSUE | "Something went wrong on our end." / "We're fixing an issue on our systems." | "Please try again shortly." | Yes |
| SYSTEM_UNAVAILABLE / OUTAGE | "System is temporarily unavailable." (banner: "Incident ongoing — we are working on it.") | "Please try after some time." | Parent incident |
| UNKNOWN_TECHNICAL / GENERIC | "We're creating a support ticket for your issue. We'll notify you once resolved." | — | Yes |

## Appendix B — Forbidden terms (never in customer output or tickets)

"downstream dependency failure", "CrashLoopBackOff", "config map missing"/"ConfigMap", "Aerospike key expired", "HTTP 503 LB backend unhealthy", pod/namespace/cluster/deployment names, service identifiers, stack traces, SQL, file paths, function names, internal hostnames/IPs, repo names, CI/CD terms, cost figures, Kubernetes/Istio/NGINX terms, internal ticket fields. Maintained as a versioned list plus regex patterns generated from the service registry (LLD §10.6).

## Appendix C — Glossary

See §4. Additional: **Summary tables** — `error_summary`, `error_fingerprint`/`fingerprint_summary`, `module_failure_rollup`, `partner_bank_status`, `service_health_summary`, `kubernetes_status` (sanitised flags), `correlation_lookup`. **T-1/T-2/T-3** — Redis / PostgreSQL / BigQuery tiers.

## Appendix D — Final guarantee (FACT R-03)

This architecture keeps all internal content private, makes Drishti reusable, makes CQRS customer-safe, enables 5.5 crore users, handles massive logs from MB/NB, supports CRM/SNOW automatically, provides instant customer resolution and ensures bank security and compliance.
