# CQRS — Customer Query Resolution System
# High-Level Design (HLD)

**AI-powered, customer-facing autonomous troubleshooting for Mobile Banking (MB) and Internet Banking (NB)**

| Field | Value |
|---|---|
| Document | CQRS High-Level Design (HLD) |
| Version | 1.4 |
| Status | Draft for architecture review |
| Date | 28 October 2026 |
| Classification | Internal |
| Product | CQRS — Customer Query Resolution System ("Ask CQR" in MB/NB) |
| Channels in scope | Mobile Banking app (React Native), Internet Banking (React) — logged-in users (LI). Non-logged-in (NLI) journey is future scope. |
| Scale baseline | 5 crore customers, 2 crore daily logins, 65+ backend microservices (MB + NB + Common Services). A login is not a CQRS request. |
| Platform | GCP (GKE, BigQuery, Cloud Logging, Pub/Sub, Memorystore Redis, Cloud SQL PostgreSQL + pgvector), **Neev AI Models** (private in-region model API), CRM, ServiceNow, Drishti AI (internal observability platform) |
| Companion documents | `CQRS-LLD.md`, `CQRS-Service-Guide.md` (what each service does, for product and engineering), `CQRS-E2E-Architecture.md`, `CQRS-Resolution-Flow.md`, `CQRS-MCP-Microservice-Architecture.md` (deploy map and diagram), `CQRS-Agent-Service-Topology.md`, `HDFC-CQRS-Agentic-Architecture.md`, `Autonomous-Banking-AI-Agent-BRD-PRD-HLD-LLD-Blueprint.md`, `TJSA-Golang-Implementation-Plan.md` |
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
| 1.1 | 22 Oct 2026 | Architecture | Production cost chapter: Neev AI Models token economics, application-log controls, and Cloud Audit **Data Access** log policy for 1.5 crore daily logins (§10.16, §13.2, §20). LLD v1.1 is the implementation of this chapter |
| 1.2 | 22 Oct 2026 | Architecture | Payment-status gate before any retry advice; immutable customer statement; grievance clock; locale fallback; contact-centre read of the frozen statement; DPDP erasure vs CERT-In retention; RACI (§5.7, §11.7, §16.1, DD-17, DD-18) |
| 1.3 | 28 Oct 2026 | Architecture | Meeting with Aditi and team. Release 1 is CRM. Release 2 adds the SDK, the custom UI, and A2A from the existing AI Banking orchestrator. The resolution loop is orchestrator, agent, and one MCP server (DD-19, DD-20, DD-21, §9.2, §9.4). DD-01 to DD-18 are unchanged |
| 1.4 | 19 Nov 2026 | Architecture | Scale restated to 5 crore customers and 2 crore daily logins. The 100,000 request/s figure is the banner cache only. The resolution chain is sized at 500 requests/s, with headroom to 1,000, then shed. Maker-checker added for customer-affecting admin changes. SDK must not call CQRS on login or on the payment submit path (§10.1, §15.2, §17.1, §20.2, NFR-01) |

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
├── 09 HLD — Observability, deployment, cost         (HLD §18–§20; §20 is the production cost chapter)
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

**Release order (DD-20).** Release 1 is internal: CRM submits the query and receives the sentence. Release 2 exposes the same engine to customers through the CQR Assistant SDK, a custom UI for customers who are not on AI Banking, and an A2A call from the existing AI Banking orchestrator. The chain in both releases is front end, `cqrs-api` or A2A, `cqrs-orchestrator`, `cqrs-agent`, `cqrs-mcp`, then the tool service (DD-19). Mobile Banking and Net Banking logs are one MCP tool, `get_safe_rca`, selected by FPN (`MBR` or `NB`).

Target outcomes: instant self-resolution for functional issues, first-time-fix improvement for technical issues, fewer avoidable complaints, lower contact-centre load, automatic and accurate CRM/ServiceNow tracking, and a cost envelope that stays flat as logins grow: **80–95 % lower BigQuery/Cloud Logging query cost** than always-on RCA (§12), **Neev AI Models called on a small minority of requests** with hard token caps (§20.4), and **Data Access audit logs off for workload reads** so production logging cannot outgrow the service (§20.6).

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

Customers who hit a failure in MB/NB today receive a generic "Something went wrong" message, raise complaints, call the contact centre, or abandon the journey. Root cause is established manually by L1–L3 teams using logs, often hours later. With 5 crore customers and 2 crore daily logins across 65+ services, even a small failure rate produces a large complaint volume and support load.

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
| G6 | Cost | RCA runs only on triggers; BigQuery/Cloud Logging spend for CQRS 80–95 % below always-on RCA baseline; log ingestion reduced 50–60 % via exclusions; Neev called on ≤ 5 % of CQRS requests; workload Data Access ingestion inside the daily GB ceiling (§20) |
| G7 | Availability | 99.95 % monthly for the Query plane; graceful degradation to safe generic messaging when any dependency is down |

### 5.4 User journey scenarios (FACT, R-09)

| Journey | Description | v1 |
|---|---|---|
| A. Logged-in user (LI) | AI agent assists authenticated customers using real-time logs (sanitised), personalised insights and action-driven guidance | **In scope** |
| B. Non-logged-in user (NLI) | Guided troubleshooting and contextual query handling for unauthenticated users, with optional transition to the logged-in flow for deeper resolution | **Future scope** |

Example customer queries: "My payment failed", "NEFT not working", "App error: Something went wrong", "Recharge is not successful", transaction failure, service error, feature not working, general query, raise a complaint.

### 5.7 Operating model (RACI)

| Activity | Accountable | Responsible | Consulted |
|---|---|---|---|
| Safe-message catalogue and deep-link allow-list | Product (MB/NB) | CQRS | Compliance, Contact centre, Payments |
| Payment-status meaning and "do not pay again" copy | Head of Payments | CQRS | Product, Compliance |
| Sanitizer contract | Drishti and CQRS jointly | Drishti (implementation), CQRS (consumer tests) | Security |
| Grievance TAT value and complaint taxonomy | Compliance | CRM (case), CQRS (clock and linkage) | Service Management |
| Neev price card and daily INR ceilings | FinOps | CQRS | AI platform, Security |
| Data Access audit exemptions | CISO | CQRS, FinOps | Drishti |
| Kill switch in production | CQRS on-call | CQRS on-call | Security, Product |

Informed on all of the above: Production Engineering, Contact centre operations, ServiceNow owners. Variant 2 (admin-portal copilot) stays on the roadmap; v1 gives the contact centre a read of the frozen customer statement only (§11.8).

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
| P9 | **Cost is a design constraint** | Neev token budgets, log exclusions, Data Access audit policy, partitioning/clustering, pre-aggregation, sampling/caching, retention tiers and budget kill switches are architectural, not after-thoughts (§20) |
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
| DD-11 | **Model Gateway is the only caller of Neev AI Models (private API, in-region). Prompts are versioned; outputs are validated against templates and a forbidden-term list** | Residency, governance, leak prevention, one place to enforce token budgets | Direct Neev calls from services; a public model endpoint |
| DD-12 | **Cache sanitised RCA per fingerprint/correlation (TTL) and per-customer resolution results** | Duplicate RCA avoided (F7), latency | No cache |
| DD-13 | **HITL ticket verification queue for low-confidence or high-impact tickets; auto-create otherwise** | Accuracy and accountability | Fully manual or fully automatic |
| DD-14 | **Pub/Sub for async work (ticket creation, learning, projections) with transactional outbox** | Reliability at 100k rps, decoupling | Synchronous ticket creation on the hot path |
| DD-15 | **Neev is not on the default path.** Catalogue, rules, fingerprints and an in-process classifier resolve the request. Neev is a fallback for low-confidence free text and an optional paraphrase, both cacheable, both hard-capped, both able to shed to templates when the daily token budget is exhausted | Token spend must stay a small fraction of CQRS cost at 2 crore daily logins. A generative call per request, or a retry loop, does not | A frontier/reasoning model inside the ReAct loop; prompt logging; unbounded output tokens |
| DD-16 | **Production Data Access audit logs (`DATA_READ`) are disabled for CQRS workload identities.** Admin Activity logs stay on. A narrow human/break-glass data-access sink is the only billed audit of reads | At this volume, `DATA_READ` on Cloud SQL, BigQuery, Secret Manager, KMS or Neev logs every read and can exceed the cost of the read itself. GCP bills each log a sink stores | Enabling project-wide Data Access logs "for compliance" and copying them into BigQuery |
| DD-17 | **On payment modules, CQRS reads transaction status before it advises the customer.** `shouldRetry=true` is legal for a payment only when status is NOT_DEBITED. SUCCESS, REVERSED, PENDING/UNKNOWN, and a status-API failure all force `shouldRetry=false`. Non-payment modules are unaffected | A UI error after UPI/IMPS/NEFT submit often means the debit is done or still in doubt. Telling the customer to pay again creates a second debit | Classifying the error string alone and attaching the catalogue retry sentence |
| DD-18 | **The sentence shown to the customer is immutable.** Template rollback, paraphrase and later catalogue edits do not rewrite it. "Raise a complaint" starts a grievance clock that dedup does not reset | Ombudsman and contact-centre disputes are about what the customer was told, at what time | Storing only the current template and re-rendering it later |
| DD-19 | **Orchestrator, agent, and one MCP server are three processes.** `cqrs-orchestrator` owns the case and the deadline. `cqrs-agent` selects tools and is the only MCP client. `cqrs-mcp` exposes the fixed catalogue in §10.5 and calls the owning service over gRPC. The agent holds no database, Drishti, or Neev credential. MCP Streamable HTTP with mTLS is the agent-to-tool hop. The agent cannot add a tool at runtime | Agreed on 28 October 2026 with Aditi and team, aligned to the AI Banking MCP-agent pattern, while keeping DD-06 | An in-process tool registry as the only deployment shape. One MCP server per tool. Runtime tool discovery |
| DD-20 | **Two audience releases, one engine.** Release 1: CRM calls `cqrs-api` and receives a staff-audience sentence. Release 2: the CQR Assistant SDK, a custom UI, and A2A from the existing AI Banking orchestrator, with customer-audience templates. Every case carries FPN `MBR` or `NB`. That FPN selects which channel Drishti may summarise | About 30 lakh customers are on AI Banking, so a custom UI is required for the rest. CQR does not rebuild the bank entry gateway or the bank-wide orchestrator | A second resolution engine for CRM. Two log APIs, one per channel |
| DD-21 | **The RCA gate and the rules adapter are code inside `cqrs-decision`, not their own deployments.** Intake, dedup, and the F7 short-circuit live in `cqrs-orchestrator`. `cqrs-model-gateway` remains the only Neev caller (DD-11). Phase-1 deployables are the 17 in §9.4. `cqrs-notify` is release 2 | A 20 ms gate does not justify a hop. A separate Neev credential on intent, guidance, and the indexer would break DD-11 | A network service per HLD box. Neev credentials on more than one deployment |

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
| FR-19 | On payment modules, read transaction status before advice. Succeeded → say so. Not debited → normal path. Pending, unknown, reversed, or status API down → do not advise a second payment | Must |
| FR-20 | Persist the exact customer sentence, template id, template version and locale at show-time. Do not rewrite it. Expose it to CRM for the contact centre | Must |
| FR-21 | "Raise a complaint" starts the grievance clock configured by Compliance. Dedup returns the original case and does not reset the clock | Must |
| FR-22 | Locale fallback to an approved template. A module is not enabled for a locale until that locale's templates are approved. Every resolution offers a path to a human | Must |

### 7.2 Non-functional requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Throughput | Resolution chain: 500 requests/s design peak, autoscale to 1,000, then shed. Banner and kill-switch answers, from edge cache: up to 100,000 requests/s, with no agent, no status read, and no Neev call. A login is not a CQRS request. Baseline: 5 crore customers, 2 crore daily logins (§17.1, §20.2) |
| NFR-02 | Latency | §5.3 G5 budgets; async fallback beyond 8 s |
| NFR-03 | Availability | 99.95 % Query plane; 99.9 % Command plane; degrade to safe generic messaging |
| NFR-04 | Statelessness | All CQRS services stateless; state in Redis/PostgreSQL/Pub/Sub |
| NFR-05 | Security | mTLS internal, token-based gateway, strict PII removal, RBAC, audit logs, secrets in Secret Manager |
| NFR-06 | Compliance | No raw logs processed by CQRS; all internal details removed; data residency in India regions; DPDP purpose limitation |
| NFR-07 | Cost | Full inventory in §20. Neev token budget with automatic template fallback; ≤ 5 % of CQRS requests call Neev at the design point; embeddings are batch-only; Data Access `DATA_READ` off for workload service accounts; application success logs sampled; BigQuery jobs carry `maximum_bytes_billed` and a partition filter; budget alerts at 50/80/100 %; load tests never call production Neev |
| NFR-08 | Observability | OpenTelemetry traces/metrics/logs with correlation ID; SLO dashboards; leak-detection alerts |
| NFR-09 | DR | RPO ≤ 5 min, RTO ≤ 30 min; active-passive across asia-south1 / asia-south2 |
| NFR-10 | Auditability | Every decision and message reproducible from audit log for 180 days online (CERT-In), archive per policy |
| NFR-11 | Explainability | Each response carries decision trace (category, rule/fingerprint/RCA source, template ID, confidence) in internal audit, not to customer |
| NFR-12 | Accessibility & language | Native text (not an image of text); labels from the channel design system; locale fallback never shows a template key or an unapproved translation (§11.9) |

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
    subgraph CALLERS["Callers"]
        CRM["CRM release 1"]
        SDK["MB / NB SDK and custom UI release 2"]
        AOS["AI Banking orchestrator release 2"]
    end
    subgraph GKE_CQRS["GKE namespace: cqrs"]
        API["cqrs-api"]
        ORCH["cqrs-orchestrator"]
        AG["cqrs-agent"]
        MCP["cqrs-mcp"]
        INT["cqrs-intent"]
        CTX["cqrs-context"]
        DEC["cqrs-decision"]
        KN["cqrs-knowledge"]
        EV["cqrs-evidence"]
        HL["cqrs-health"]
        GD["cqrs-guidance"]
        MGW["cqrs-model-gateway"]
        TK["cqrs-tickets"]
        LEARN["cqrs-learning"]
        PROJ["cqrs-projections"]
        ADMIN["cqrs-admin"]
    end
    subgraph GKE_DR["GKE namespace: drishti"]
        SAFE["drishti-safe-api"]
        DRE["drishti-rca-engine"]
    end
    subgraph DATA["Managed data"]
        PG[("Cloud SQL + pgvector")]
        RD[("Redis")]
        PS["Pub/Sub"]
        BQS[("BigQuery summary")]
        BQR[("BigQuery raw, Drishti only")]
        VX["Neev AI Models"]
    end
    SNOW["ServiceNow"]
    CS["Status and rules APIs"]

    CRM -->|HTTPS| API
    SDK -->|HTTPS| API
    AOS ==>|A2A| ORCH
    API --> ORCH --> AG -->|MCP| MCP
    MCP --> INT & CTX & DEC & KN & EV & HL & GD & MGW & TK
    EV -->|"gate open"| SAFE --> DRE --> BQR
    CTX --> CS
    DEC --> CS
    MGW --> VX
    KN --> PG
    TK --> PS --> TK
    TK --> CRM & SNOW
    PROJ --> BQS
    PROJ --> PG
    LEARN --> PG
    ADMIN --> PG
    HL --> RD
```

### 9.3 Mapping to the 10-stage resolution-flow poster (R-06)

| Poster stage | Deployable (DD-19) |
|---|---|
| 1 Mobile Banking App / Net Banking | Release 2: CQR Assistant SDK and the custom UI. Release 1 caller is CRM |
| 2 CQRS API Gateway | `cqrs-api`. Device risk and bot scoring stay on the bank edge |
| 3 Intent Detection Engine | `cqrs-orchestrator` for intake, then `cqrs-intent` and `cqrs-context` through MCP |
| 4 Safe RCA Fetch | `cqrs-decision` runs C1–C7 / F1–F7. `cqrs-evidence` calls Drishti only when the gate returns run. `cqrs-knowledge` and `cqrs-health` are the other evidence tools |
| 5 Resolution Engine | `cqrs-agent` plans. `cqrs-decision` applies rules and the next action |
| 6 Functional or Technical? | `cqrs-intent` plus `cqrs-decision` |
| 7 Error Classification (known / unknown) | `cqrs-knowledge` fingerprint and pattern search |
| 8 Supporting Data Sources | Drishti for raw logs. `cqrs-projections` for summary tables. `cqrs-knowledge` for runbooks |
| 9 Ticketing Systems | `cqrs-tickets` to CRM and ServiceNow |
| 10 Customer-Safe Output | `cqrs-guidance`. Neev paraphrase, when flagged, goes through `cqrs-model-gateway` |

### 9.4 Phase-1 deployables (DD-21)

Seventeen workloads. `cqrs-notify` is the eighteenth and ships only in release 2. The SDK is a client.

| # | Deployable | Owns |
|---|---|---|
| 1 | `cqrs-api` | Query plane `/v1/cqrs/q/**` and command plane `/v1/cqrs/c/**`. Was `cqrs-gateway` |
| 2 | `cqrs-orchestrator` | Case, dedup, F7 short-circuit, deadline. Was `cqrs-intake` plus the workflow half of `cqrs-resolution` |
| 3 | `cqrs-agent` | Bounded loop. Only MCP client. Was the loop half of `cqrs-resolution` |
| 4 | `cqrs-mcp` | Fixed tool catalogue. One server |
| 5 | `cqrs-intent` | Catalogue, fingerprint, in-process classifier |
| 6 | `cqrs-context` | Ownership check and the DD-17 status read |
| 7 | `cqrs-knowledge` | pgvector over sanitised chunks |
| 8 | `cqrs-evidence` | Drishti Safe API client. Was the safe-RCA client |
| 9 | `cqrs-health` | Redis snapshot of service and partner-bank health |
| 10 | `cqrs-decision` | Rules adapter and the RCA gate. Was `cqrs-rules` and `cqrs-rca-gate` |
| 11 | `cqrs-guidance` | Templates, forbidden terms, frozen sentence. Was `cqrs-explain` |
| 12 | `cqrs-model-gateway` | Only Neev caller. Was `model-gateway` |
| 13 | `cqrs-tickets` | Outbox, HITL, CRM, ServiceNow. Was `cqrs-ticket` |
| 14 | `cqrs-learning` | Feedback and pattern promotion |
| 15 | `cqrs-projections` | Summary-table job. The only BigQuery identity. Was `cqrs-projection-workers` |
| 16 | `cqrs-indexer` | Batch embeddings through the model gateway |
| 17 | `cqrs-admin` | Catalogue, templates, flags, kill switch, banner, HITL API |

`drishti-safe-api` stays in the Drishti namespace (DD-02). It is not one of the seventeen.

---

## 10. Component design

Each component lists: purpose, responsibilities, inputs/outputs, key interfaces, state, scaling, failure behaviour.

### 10.1 CQR Assistant SDK (MB / NB)

- **Purpose:** embed CQRS in Mobile Banking and Net Banking without a second login and without sitting on the payment path.
- **Call rule:** a login, a splash, a balance refresh, and a payment submit do **not** call CQRS. At 2 crore logins a day, those calls would be the login rate, not the help rate. The SDK calls `cqrs-api` only when the customer opens Ask Now, the channel already has a failure event, or CRM asks. The banner read is a separate cached GET and does not open a case.
- **Session:** reuse the live channel JWT. CQRS checks issuer, audience, expiry, and device binding. The product header `MBR` or `NB` is set by the channel. A customer id in the body is ignored.
- **Deep link:** the response carries a channel route id. The model does not invent a URL. The app navigates.
- **Responsibilities:** show the assistant entry; build the payload (channel, customer token, transaction ID, device context, error code/message, module, timestamp, correlation ID — mandatory; screenshot upload future scope); render the response (cause, next step, retry instructions, ticket confirmation); show the system-wide incident banner; collect consent and feedback; poll ticket status.
- **Interfaces:** `POST /v1/cqrs/q/resolve`, `GET /v1/cqrs/q/resolutions/{id}`, `GET /v1/cqrs/q/status-banner`, `POST /v1/cqrs/c/tickets`, `GET /v1/cqrs/q/tickets/{ref}`, `POST /v1/cqrs/c/feedback`.
- **Failure behaviour:** if CQRS is unreachable, show the app's standard error with "Try again" and an offline "Raise a complaint" link. The SDK timeout is short and is not retried in a loop. Login, payment submit, and card authorisation do not wait on CQRS.

### 10.2 CQRS API Gateway (`cqrs-api`, formerly `cqrs-gateway`)

- **Purpose:** secure, scalable entry point behind the existing edge chain. Release 1 caller is CRM. Release 2 callers are the SDK and the custom UI. Device risk stays on the bank edge.
- **Responsibilities:** authentication (channel JWT/OAuth token validation; mTLS inside the mesh); request validation and enrichment (schema, module, app version normalisation); **PII masking** before anything is logged; **rate limiting & throttling** (per customer, per device, per module, global); **fraud guard** (velocity anomalies, scripted abuse, blocked devices, suspicious patterns handed to the fraud service); routing to Query vs Command plane; correlation ID enforcement (reject if absent, never generate silently in production).
- **State:** Redis token buckets; deny lists.
- **Scaling:** HPA on RPS and CPU; stateless.
- **Failure behaviour:** Redis down → local fallback limiter with conservative limits; auth service down → reject with retryable 503 (never bypass auth).

### 10.3 Query Intake Service (inside `cqrs-orchestrator`, formerly `cqrs-intake`)

- **Purpose:** lightweight ingestion of resolution requests. This is a package of `cqrs-orchestrator`, not a separate deployment (DD-21).
- **Responsibilities:** persist the request (masked) with status `RECEIVED`; de-duplicate by `(correlationId, errorCode)` within a short window; **duplicate cached result** short-circuit (F7); normalise metadata; publish `cqrs.resolution.requested` for analytics; hand off to intent classification synchronously.
- **Outputs:** `resolution_request` row; `resolutionId`.

### 10.4 Intent Detection & Classification Engine (`cqrs-intent`)

- **Purpose:** answer three questions — *Is this functional? Is this technical? Is this a known pattern?*
- **Inputs:** error code/message, module (UPI, NEFT, IMPS, Cards, Login, BillPay, Payments), transaction ID, telemetry summary, customer profile & history (recent failures, cooling periods), free text (for Ask CQR).
- **Method (ordered, deterministic first):**
  1. **Error-code mapping** against the MB/NB error catalogue & rulebooks → `FUNCTIONAL | TECHNICAL | UNKNOWN`, module, candidate template.
  2. **Business-rule engine** check (cooling periods, limits, memo/freeze, KYC, daily limit) → functional confirmation.
  3. **Fingerprint lookup** in `fingerprint_summary` / `error_summary` → known/unknown.
  4. **In-process classifier** for free-text queries and ambiguous codes, with a Neev Tier S fallback only when confidence is below 0.6 (§10.16). Output is constrained to the taxonomy. The classifier does not see raw logs.
  5. **Context extraction** (error code, txn ID, device info) and **customer profile & history** lookup.
- **Outputs:** `IntentDecision {issueType, module, known, fingerprint, confidence, candidateTemplateId, extractedContext}`.
- **Routing:** Functional → immediate resolution; Technical → resolution pipeline; Unknown → resolution pipeline with RCA gate.

### 10.5 Resolution Engine — Autonomous CQRS Agent (`cqrs-resolution`)

- **Purpose:** the "brain" of CQRS (customer-facing). Borrowed from Drishti's ReAct agent pattern ("plan → act → observe → repeat"), adapted for MB/NB and bounded.
- **Deployment (DD-19):** `cqrs-orchestrator` persists the case and stops the loop at three iterations. `cqrs-agent` chooses the next tool. `cqrs-mcp` invokes it. The logical roles below are not separate agents and they do not call one another.
- **Responsibilities:** invoke sanitised Drishti signals (through the gate), apply MB business rules, cool-off periods, account rules and channel rules; determine next-best action; decide whether a ticket is needed; convert functional failures to customer-friendly explanations; convert technical disruptions to "system issue" messaging; map RCA categories to customer actions (retry, wait, cancel).
- **Sub-agents (logical roles, FACT R-01). Each tool is an MCP method whose owner is named in §9.4:**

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

- **ReAct loop (bounded):** Plan (identify issue type) → Act (rules, pattern search, gate/RCA, health summary) → Observe (evaluate data) → Repeat (max 3 iterations, wall-clock budget) → Resolve (customer response or ticket) → Learn (store evidence). Each Act is an MCP call. Tools inside one iteration may run in parallel and still count as one iteration. The loop does not call Neev. Token spend is confined to `cqrs-model-gateway` (§10.16). Embeddings are refreshed by `cqrs-indexer`, not inside the loop. One `get_safe_rca` per case. FPN on the case selects Mobile Banking or Net Banking inside that tool.
- **State:** none between requests; per-request context in memory; caches in Redis.
- **Failure behaviour:** any tool timeout → degrade to the best safe response available (template by category) and flag `degraded=true` in audit.

### 10.6 RCA Trigger Gate (inside `cqrs-decision`, formerly `cqrs-rca-gate`)

- **Purpose:** implement the exact decision logic that runs **before** any expensive RCA (BigQuery + Cloud Logging), optimised for cost and throughput at 5.5 crore customers (R-04). The gate is code and tests inside `cqrs-decision`. MCP exposes it as part of `decide`. It is not its own Deployment (DD-21).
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

### 10.9 Customer Error Explanation Engine / Response Composer (`cqrs-guidance`, formerly `cqrs-explain`)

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

### 10.10 Business Rules Engine client (inside `cqrs-decision`, formerly `cqrs-rules`)

- **Purpose:** functional validation using the MB/NB functional rules DB (cooling periods, limits, account and transaction rules, module-specific rules, error to functional mapping, next-best-action rules). Called through the MCP tool `decide`.
- **Implementation:** adapter to the existing MB/NB rule services through Common Services; local cache (Redis, short TTL) of static rule tables; versioned rule snapshots for audit.

### 10.11 Ticket Orchestrator (`cqrs-tickets`, formerly `cqrs-ticket`) with HITL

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
- Every job is partition-pruned and capped with `maximum_bytes_billed` (§20.7). Projections do not scan raw log tables.

### 10.16 Model Gateway — Neev AI Models (`cqrs-model-gateway`)

- **Purpose:** the only component allowed to call **Neev AI Models**. Neev is the bank's approved model platform, reached over a private in-region API (Private Service Connect or an in-VPC endpoint). CQRS does not call a public model endpoint, and no other service holds Neev credentials. `cqrs-intent`, `cqrs-guidance`, and `cqrs-indexer` call this gateway over gRPC. They do not call Neev.
- **Operations:** `Classify` (Tier S, small model, enum/JSON only), `Paraphrase` (Tier G, only when the paraphrase flag is on), `Embed` (batch, never on the customer request path).
- **Call ladder (DD-15):** error catalogue → business rules → known fingerprint → in-process classifier → exact prompt cache → semantic cache → Neev. Any step that is confident stops the ladder. The ReAct loop in §10.5 calls tools; it does **not** call Neev on each iteration.
- **Token contract:** hard input and output caps enforced in the adapter before the HTTP call; `temperature=0`; one candidate; one schema-repair retry then template fallback (a retry is a second billed call). Static system prompt is a Neev cached prefix when the platform supports context caching, so the repeated prefix is billed at the cache-read rate.
- **What is never sent to Neev:** raw logs, stack traces, the internal RCA, service names, customer PII, account numbers, free-text longer than the cap. The customer utterance is masked first.
- **What is never stored:** prompt text and completion text. Production Neev request/response logging is **off**. CQRS records model id, prompt version, operation, token counts, cache hit, latency and correlation id as metrics plus a daily aggregate (§20.4).
- **Shed:** per-request cap, per-customer daily cap, per-channel daily cap, global daily INR budget. At 100 % of budget the gateway stops calling Neev and returns `BUDGET_EXHAUSTED`; callers render the approved template. Alert at 50 % and 80 %.
- **Load and shadow traffic** use a stub adapter. A production Neev key is not mounted in those environments.

---

## 11. End-to-end flows

### 11.1 Main sequence — customer query to resolution or ticket (20 steps, R-08)

```mermaid
sequenceDiagram
    autonumber
    actor C as CRM or customer
    participant API as cqrs-api
    participant OR as cqrs-orchestrator
    participant AG as cqrs-agent
    participant MCP as cqrs-mcp
    participant DEC as cqrs-decision
    participant EV as cqrs-evidence
    participant SAL as drishti-safe-api
    participant DR as Drishti RCA
    participant GD as cqrs-guidance
    participant TK as cqrs-tickets

    C->>API: Issue, FPN, correlationId, transactionId
    API->>OR: Validated request
    OR->>AG: Open episode
    AG->>MCP: classify, context, pattern, health
    MCP->>DEC: decide, includes the RCA gate
    alt Gate returns run
        AG->>MCP: get_safe_rca
        MCP->>EV: gRPC
        EV->>SAL: Safe API
        SAL->>DR: Internal only
        DR-->>SAL: Internal RCA
        SAL-->>EV: Safe RCA Object
        EV-->>AG: Safe object, or SANITIZE_FAILED
    else Gate suppresses
        DEC-->>AG: run false
    end
    AG->>MCP: render_guidance
    MCP->>GD: gRPC
    GD-->>AG: Frozen sentence
    opt Ticket required
        AG->>MCP: propose_ticket
        MCP->>TK: Outbox
        TK-->>AG: Provisional reference
    end
    AG-->>OR: Episode result
    OR-->>API: Sentence and reference
    API-->>C: Staff or customer sentence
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
| Intermittent | Ask the customer to retry with specific steps and a retry-after window, only when money movement is `NOT_DEBITED` or the module is not a payment (§11.7) |
| System down | Show "Incident ongoing" banner; suppress duplicate tickets; auto SNOW critical alert |

### 11.5 Agentic flow (R-09, "Prospective flow — CQR agentic flow")

CRM or the channel calls `cqrs-api`. The orchestrator opens the case. The agent plans. MCP calls `classify_issue`, `get_context`, `search_known_pattern`, and `get_service_health` in parallel. `decide` applies rules, the payment gate, and C1–C7 / F1–F7. `get_safe_rca` runs only when the gate returns run. `render_guidance` freezes the sentence. `propose_ticket` writes the outbox when DD-09 requires it. Learning consumes the completion event. The agent never calls another product agent. An origination intent returns `OUT_OF_SCOPE` so the AI Banking orchestrator can route it.

### 11.6 Async and degraded paths

- **Async RCA:** if the sanitised RCA is not available within the sync budget, CQRS returns `202` with a provisional safe message ("We're checking this for you") and completes via push notification / polling of `GET /v1/cqrs/q/resolutions/{id}`.
- **Drishti unavailable:** category-level generic message; ticket decision falls back to frequency + health summaries; incident raised internally.
- **CRM/SNOW unavailable:** customer receives a provisional reference (`CQR-…`) from the outbox; real IDs are back-filled and notified.
- **Kill switch:** CQRS responds with the standard app error and a working "Raise a complaint" link. The kill switch does not remove the path to a human.

### 11.7 Payment status before advice (DD-17)

Payment modules are UPI, IMPS, NEFT, RTGS, fund transfer, cards and bill pay. For these, `cqrs-context` calls the existing MB/NB **transaction-status API** (read-only) before `cqrs-guidance` runs. The call is the MCP tool `get_context`. CQRS does not post a payment, reverse a payment, or read core banking directly.

```mermaid
flowchart LR
    A["Payment-module request"] --> B["Transaction-status API"]
    B --> C{"Money movement"}
    C -->|Succeeded| D["Tell the customer it succeeded · no retry · no RCA · no ticket"]
    C -->|Not debited| E["Catalogue / rules / RCA path · retry only if the template says so"]
    C -->|Reversed| F["Tell the customer it was reversed · no second payment"]
    C -->|Pending, unknown, or status API down| G["Do not pay again · check status · shouldRetry false"]
```

| Status | Customer action | `shouldRetry` | RCA |
|---|---|---|---|
| `SUCCEEDED` | Show success and a receipt deep link, even when the app painted an error | false | No |
| `NOT_DEBITED` | Normal functional or technical resolution | From the approved template | Per §12 |
| `REVERSED` | Say the amount was reversed or is being reversed | false | No, unless the customer then raises a complaint |
| `PENDING_UNKNOWN` | "We are still confirming this payment. Please do not pay again." Deep link opens status, not a new payment | false | No |
| Status API timeout or error | Same as `PENDING_UNKNOWN` | false | No |

A pending or unknown result **overrides** a partner-bank or technical template that would otherwise say "retry". Neev paraphrase is skipped for these four non-`NOT_DEBITED` states so a model cannot reintroduce a second-payment instruction. The safe action code is `CHECK_STATUS` or `VIEW_RECEIPT` or `NONE`, never `PAY_AGAIN`.

Non-payment modules (login, general FAQ) skip this call. `moneyMovement` is `NOT_A_PAYMENT`.

### 11.8 Frozen statement and grievance clock (DD-18)

The response that left the composer is stored on `resolution_result` and is what the app, the poll API, the push and the CRM case all show. A later template edit or rollback changes the next customer, not this one. The database rejects an update of `customer_message`, `template_id`, `template_version` and `advice_locale`.

CRM and the contact-centre desktop call `GET /internal/v1/cqrs/statements/{crmReference}` (SSO, role `agent`). The payload is the frozen sentence, locale, time shown, category, template id and ticket status. It does not include the decision trace, the Safe RCA object, or service names. This is the v1 agent view. Variant 2 (draft replies, knowledge search) remains roadmap.

"Raise a complaint" sets `complaint_opened_at` once. Dedup, parent-incident linking and a second tap return that case. The TAT due time is `complaint_opened_at + GRIEVANCE_TAT`, and the duration is configuration owned by Compliance, not a constant in code.

### 11.9 Locale, accessibility and a path to a human (FR-22, NFR-12)

| Rule | Behaviour |
|---|---|
| Locale | Requested locale if an **approved** template exists; otherwise `en-IN`. A missing translation never renders the template key or an empty string |
| Enablement | `cqrs.enabled` for a module × channel × locale stays off until every active template for that module has an approved row in that locale |
| Paraphrase | Tier G may rephrase an approved sentence in the same locale. It may not translate |
| Accessibility | The SDK renders the message as native text in the channel design system (dynamic type, screen-reader label, contrast). It does not rasterise the sentence into an image |
| Human path | Every completed, async, degraded and kill-switch response includes "This didn't help / Raise a complaint" |
| Offline app | The SDK shows the last cached banner if it has one. On a payment module with no network after submit, the local string is the pending copy ("do not pay again"), not a retry |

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
| Data Access audit policy | `DATA_READ` off for CQRS workload identities; one narrow human sink; never copy data-access logs into BigQuery (§20.6) |
| Neev token ladder | No model call on catalogue / rules / known fingerprint; embeddings batched; prompt logging off (§20.4) |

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

| Hop | Protocol |
|---|---|
| CRM, custom UI, SDK → `cqrs-api` | HTTPS JSON. Query `/v1/cqrs/q/**`, command `/v1/cqrs/c/**`. Header `X-FPN` is `MBR` or `NB` |
| AI Banking orchestrator → `cqrs-orchestrator` | A2A over mTLS. Release 2 only. One skill: resolve a CQRS issue. CQR does not call FD, RD, deposits, fund transfer, statement, home loan, or credit card |
| `cqrs-api` → orchestrator, orchestrator → agent, MCP → tool services, intent and guidance → model gateway | gRPC, mTLS |
| `cqrs-agent` → `cqrs-mcp` | MCP Streamable HTTP, mTLS. The agent is the only client |
| `cqrs-model-gateway` → Neev | HTTPS to the governance host. The only Neev credential |
| `cqrs-evidence` → Drishti Safe API | The contract in §14.1 |
| `cqrs-tickets` → CRM and ServiceNow | HTTPS, OAuth client credentials, outbox |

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
        G["cqrs-api"] --> S["orchestrator, agent, MCP, tools"]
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
| Authorisation | Customer can only query own correlation/transaction IDs (ownership check via customer context). A body field does not override the token. Staff reads require the CRM entitlement and then the case check. Roles: customer, staff reader, operator, auditor (read-only), approver. The person who drafts a template, a catalogue change, a tool allow-list change, a banner, or a kill switch cannot approve it. Both actions are audited. Break-glass is time-bound and pages the SOC. OPA: the customer plane cannot call a raw-log tool or a payment command |
| Data protection | PII masking at ingress; field-level encryption for transaction identifiers; CMEK for Cloud SQL/BigQuery/GCS; TLS everywhere; secrets in Secret Manager; no PAN ever (PCI scope minimisation) |
| Rate limiting & abuse | Per-customer, per-device, per-module and global token buckets; burst protection during outages (collapse to banner); fraud guard rules; CAPTCHA/step-up delegated to app for anomalous patterns |
| Leak prevention | Sanitizer schema + forbidden-term list at boundary; second forbidden-term validator at `cqrs-explain` output; DLP scan of ticket payloads; automated leak tests in CI (§21.4) |
| LLM security | Prompt registry (versioned, reviewed); no raw logs or internal text in prompts; tool outputs are structured, not free text; output schema validation; prompt-injection filters on customer free text; LLM cannot call write tools (DD-06) |
| Audit | Immutable audit events for every decision, sanitisation, ticket, admin change (who/what/when/why) with correlation ID |
| Network | Private GKE, NetworkPolicies per namespace, egress gateway allow-list (CRM, SNOW, Neev private API), no public IPs, no Cloud NAT path to Neev |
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
| RBI Digital Payment Security Controls (2021) | No change to payment auth. CQRS is read-only to payment systems. Login and payment submit do not call CQRS |
| RBI limited liability in unauthorised electronic banking transactions (6 July 2017) | Status is read before any retry sentence. A pending, unknown, reversed, or failed status read tells the customer not to pay again. The frozen sentence is the record of what the customer was told |
| RBI harmonised TAT for failed transactions (20 September 2019) | CQRS does not start a reversal and does not quote a reversal time of its own. Scheme status stays with the payment system of record |
| RBI storage of payment system data (6 April 2018) | Case data, audit, and model calls stay in asia-south1 and asia-south2. No public model endpoint |
| RBI IT Governance / Outsourcing | Managed services within GCP India regions; Neev AI Models in-region under the bank's vendor register; BCP/DR (§17.4) |
| CERT-In Directions | 180-day log retention for CQRS audit/security logs within India; incident reporting via SOC |
| PCI DSS | No PAN/CVV in CQRS; card module uses tokenised references only |
| RBI FREE-AI / responsible AI | Explainable decisions (deterministic trace), human oversight (HITL, kill switch), fairness monitoring of outcomes by segment, customer can always reach a human ("Raise a complaint") |
| Compliance statements from source (FACT R-03) | No raw logs processed by CQRS; all internal details removed; fully customer-safe |

### 16.1 Erasure, legal hold and the frozen statement

| Request | What CQRS does |
|---|---|
| Data-principal erasure (DPDP), executed by the bank's existing erasure process | Delete or irreversibly tokenise direct identifiers in `resolution_request` (device payload, masked free text) for that customer hash. The frozen customer sentence stays for the CERT-In window because it is the bank's record of what was communicated |
| CERT-In 180 days | Audit and the frozen statement remain in India for 180 days, then follow the archive policy in §13.5 |
| Template rollback | Does not rewrite sentences already shown (§11.8) |
| Hold for a dispute or regulator request | `legal_hold` on the resolution blocks the erasure job until Compliance clears it |

CQRS does not run its own erasure portal. It exposes an internal, audited erasure API that the bank's existing data-principal workflow calls.

---

## 17. Non-functional architecture

### 17.1 Scalability (FACT R-03 + design)

- Stateless services; horizontal autoscaling (HPA on in-flight requests, CPU, and latency); Redis for cache and limits; async job processing for tickets, learning, and projections.
- CQRS must be **thin, stateless, and off the login and payment-submit paths**. Drishti stays behind the safe API. CQRS stores sanitised results, not raw logs.
- Capacity model is §20.2: **5 crore customers, 2 crore logins/day**. A login does not enter CQRS. **2–5 %** of logins become a resolution; size and cost for the high end (**10 lakh resolutions/day**). That is about 12 requests/s on average. A peak hour that carries 20 % of the day, with a 4× second spike, is about 220 requests/s. The resolution chain (agent, MCP, status, knowledge, guidance) is sized for **500 requests/s**, autoscales to **1,000**, and then sheds to the template. The **100,000 requests/s** ceiling is only the cached banner and the kill-switch answer. Once the banner is active, those requests do not call Neev, the agent, or the transaction-status API. About 70 % of ordinary resolutions end on the functional or known path with no RCA. Phase 0 confirms the 2–5 % band before the ceilings are treated as measured.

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
| Metrics | RPS, latency per hop, cache hit ratio, RCA trigger rate by condition (C1–C7), suppression rate (F1–F7), ticket creation rate, dedup rate, sanitizer rejections, forbidden-term blocks, Neev calls and tokens by operation and tier, Neev cache-hit ratio, Neev budget remaining, BigQuery bytes billed, Cloud Logging GB ingested, Data Access log GB, cost per resolution. No customer id, correlation id or error string as a metric label |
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
        VX1["Neev AI Models"]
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

This section is the production cost baseline for architecture and FinOps approval. Volume is the design constraint: **5 crore customers, 2 crore daily logins**, 65+ MB/NB services, a resolution chain sized to 500 requests/s, and a banner-cache ceiling of 100,000 requests/s during an outage. Prices move; every control below is a mechanism, and the rupee rates are configuration read from the Neev price card and the GCP billing export, not constants in code.

### 20.1 What is billed (nothing in this list is optional)

| # | Cost line | Who incurs it | What makes it explode | Control section |
|---|---|---|---|---|
| 1 | Neev input tokens | Every `Classify` / `Paraphrase` / `Embed` HTTP call | A model call per CQRS request; large prompts; logs pasted into the prompt; ReAct calling Neev each step | §20.4 |
| 2 | Neev output tokens | Same calls | Uncapped generation, chain-of-thought, `candidateCount > 1` | §20.4 |
| 3 | Neev cached-prefix tokens | Repeated system prompt | Paying full input price for a static prefix on every call | §20.4 |
| 4 | Neev embedding tokens | Knowledge ingestion | Re-embedding unchanged chunks; embedding on the request path | §20.4 |
| 5 | Neev retries | Gateway and the platform | Schema failure retried without a cap; client retries without an idempotency key | §20.4 |
| 6 | Neev request/response logs | Neev platform and Cloud Logging | Prompt logging left on in production (also a PII defect) | §20.4, §20.6 |
| 7 | Cloud Logging ingestion | Application, Envoy, GKE, LB | One line per hop per success; health checks; debug; bodies | §20.5 |
| 8 | Duplicate log sinks | Each bucket that stores a copy | `_Default` plus a BigQuery sink plus a GCS sink of the same stream | §20.5 |
| 9 | Log retention and Log Analytics | Buckets upgraded or kept 30 days | High-volume buckets on Log Analytics | §20.5 |
| 10 | Data Access audit logs | `DATA_READ`, `DATA_WRITE`, `ADMIN_READ` | Project-wide Data Access enabled; Cloud SQL/BigQuery/KMS/Secret Manager/Neev reads logged | §20.6 |
| 11 | BigQuery on-demand bytes | Drishti RCA and CQRS projections | `SELECT *`, missing partition filter, scanning raw logs for a customer answer | §20.7 |
| 12 | BigQuery slot reservations | Drishti, if purchased | A reservation sized for peak and left idle; CQRS must not buy a second one | §20.7 |
| 13 | Pub/Sub delivery | Each subscription delivery | Fat payloads, extra subscriptions, long retention, DLQ loops | §20.8 |
| 14 | Memorystore | GB-hour | Caching prompts or raw RCA | §20.8 |
| 15 | Cloud SQL | vCPU, RAM, storage, HA, PITR, backups | Storing logs; unbounded JSON growth | §20.8 |
| 16 | GKE | vCPU, RAM, Istio sidecar, system logs | Oversized requests; HPA min set to the max; system logs at full verbosity | §20.8 |
| 17 | Network | PSC, NAT, egress | Reaching Neev through Cloud NAT or the public internet | §20.8 |
| 18 | Traces and custom metrics | Cloud Trace, Cloud Monitoring | 100 % tracing; customer id as a metric label | §20.5 |
| 19 | CRM / ServiceNow | Per case / per incident, plus API | Ticket per functional error; ticket storm in an outage | §20.8 |
| 20 | Customer notification | SMS is a direct rupee cost | SMS on every ticket update | §20.8 |
| 21 | DR idle capacity | asia-south2 | A full-size standby calling Neev | §20.8 |
| 22 | Non-prod and load tests | Neev and log ingestion | k6 or shadow traffic pointed at production Neev | §20.9 |
| 23 | Billing-export queries | The FinOps dataset itself | Unfiltered scans of the export | §20.10 |

### 20.2 Volume model (design point)

| Quantity | Figure | Basis |
|---|---|---|
| Customers | 5 crore | Given scale baseline (19 Nov 2026) |
| Daily logins | 2 crore | Given scale baseline. Average about 231 logins/s. This traffic does not enter CQRS |
| CQRS requests / day | 10 lakh design point (range 4–10 lakh) | **ASSUMPTION:** 5 % of logins produce a failure event or an Ask Now tap. Validate in Phase 0 from channel telemetry. The other 95 % of logins never enter CQRS |
| Resolution peak | 500 requests/s sized, 1,000 requests/s before shed | 20 % of the design day inside one hour is about 56 requests/s. A 4× spike is about 220 requests/s. 500 is headroom, not a measured peak |
| Outage peak | Banner cache, up to 100,000 requests/s | Banner and kill-switch text. **Zero agent calls, zero Neev calls, zero status reads, zero new ServiceNow incidents** |
| Neev calls / day | ≤ 5 % of CQRS requests (≤ 50,000 at the design point) | **Target (DD-15).** Catalogue, rules, fingerprint and the in-process classifier absorb the rest |
| Tokens per Neev classify | ≤ 256 input, ≤ 32 output | Adapter cap, Tier S |
| Tokens per paraphrase | Cached prefix + ≤ 200 dynamic input, ≤ 120 output | Adapter cap, Tier G, flag off by default |
| Embedding calls on the request path | 0 | Batch on KB publish only |

Identity used by the budget service (rates come from the Neev price card):

```
daily_inr =
    classify_calls     * (in_tokens * rate_in_S + out_tokens * rate_out_S) * (1 - exact_cache_hit)
  + paraphrase_calls   * (prefix_tokens * rate_cache + suffix_tokens * rate_in_G + out_tokens * rate_out_G) * (1 - semantic_cache_hit)
  + embed_tokens_batch * rate_embed
```

A worked anti-pattern, so the cap is not abstract: 10 lakh requests × a 2,000-token prompt × a generative output of 300 tokens, with one retry, is on the order of **4–5 billion tokens/day**. The ladder in §20.4 exists to keep the realised figure at a few tens of millions of tokens/day or below, almost all of them Tier S or cache hits.

### 20.3 Where cost is avoided before any platform call

```mermaid
flowchart LR
    A["CQRS request"] --> B{"Catalogue, rules or known fingerprint?"}
    B -->|yes| Z["Approved template · 0 Neev tokens · no log query"]
    B -->|no| C{"In-process classifier confident?"}
    C -->|yes| Z
    C -->|no| D{"Exact or semantic cache?"}
    D -->|hit| Z2["Cached decision · 0 Neev tokens"]
    D -->|miss| E{"Channel token budget remaining?"}
    E -->|no| Z
    E -->|yes| F["Neev Tier S classify · cap 256 in / 32 out"]
    F --> G{"Paraphrase flag and cache miss?"}
    G -->|no| H["Customer template"]
    G -->|yes| I["Neev Tier G · cached prefix · cap 120 out"]
```

RCA cost is avoided separately by C1–C7 / F1–F7 (§12): functional errors and known fingerprints never start a BigQuery or Cloud Logging query.

### 20.4 Neev AI Models — API token cost

**DESIGN DECISION DD-11 / DD-15.** `model-gateway` is the only client. It calls three Neev model ids, and no others, on the customer path:

| Tier | Neev model class | Used for | Not used for | Caps |
|---|---|---|---|---|
| S | Small classification model (SLM) | Free-text intent when the in-process classifier is below 0.6, or the catalogue returns `UNKNOWN` and free text is present | Customer answers, RCA, ticket text | 256 input tokens, 32 output tokens, JSON schema of the taxonomy enum |
| G | Generative model, smallest approved id | Optional paraphrase of an **already approved** template | Deciding category, financial truth, ticket creation | Cached system prefix + ≤ 200 dynamic tokens, 120 output tokens |
| E | Embedding model, 768-d | KB and safe-pattern chunks whose content hash is not already stored | Any customer request | Batch, nightly or on publish; chunks skipped when `sha256(text)` matches |

Rejected for the customer path: reasoning models, long-context models, multi-candidate generation, and any model that returns chain-of-thought. Those price output tokens far above Tier S and add latency past the 1.2 s gateway budget.

**Controls on every call**

| Control | Rule |
|---|---|
| Deterministic first | Catalogue, rules, fingerprint, in-process n-gram classifier. Neev is the fallback, not the classifier of record |
| ReAct does not call Neev | The loop (max 3 steps) invokes tools. It does not send a prompt per step |
| Exact cache | Key `sha256(model_id \| prompt_version \| canonical_input)`. Redis TTL 24 h for classify, 7 d for paraphrase. A hit returns the previous structured output and records zero tokens |
| Semantic cache | Paraphrase only: if cosine similarity of the template-plus-vars embedding to a cached entry ≥ 0.97, reuse the cached sentence. The embedding used for this lookup is the stored chunk vector, not a fresh Neev call |
| Context cache | The approved system prompt is registered as a Neev cached prefix. Billed at the cache-read rate. The dynamic suffix is the masked utterance only |
| Truncate before send | The adapter counts tokens with the Neev tokenizer (or the model family's tokenizer) and truncates. It does not send and hope the platform truncates — platforms still bill received input |
| Output cap | `maxOutputTokens` set on the request. `temperature=0`. `candidateCount=1`. Stop sequences on the JSON closer |
| One repair | If schema validation fails, one repair call with a shorter instruction, counted against the same budget. Second failure → template, no further call |
| No double billing on retry | Client timeout does not retry a Neev call (the platform may have billed the first). Idempotency key is the resolution id + operation, retained 10 minutes, so a duplicate delivery of the same resolution cannot call Neev again |
| PII gate | Unmasked mobile, account, PAN, card or email → the call is refused locally. A refused call costs zero tokens |
| Prompt logging off | Neev server-side request/response logging disabled in production. Vertex-style predict-request logging, if Neev sits on Vertex under the bank's tenancy, is disabled. CQRS does not write prompt or completion into Cloud Logging, Postgres or Pub/Sub |
| Bulkhead | A process-wide concurrency limit and a token-per-second smoother. A traffic spike spends the budget over the day; it cannot spend it in five minutes |
| Per-customer cap | Default 20 Neev calls / customer / day (hashed customer id). Protects against scripted clients that pass the edge rate limit slowly |
| Shed | At 100 % of the channel daily INR budget, `Classify` and `Paraphrase` return `BUDGET_EXHAUSTED`. The customer still receives the approved template. Embeddings pause independently when their own budget is exhausted |
| Labels | Every call: `app=cqrs`, `env`, `op`, `tier`, `channel`, `module`, `prompt_version`. Used to reconcile the Neev usage export |
| Reconciliation | Daily job: Neev usage export vs CQRS counters. Drift above 5 % pages FinOps (uncaptured retries, a second client, logging left on) |
| Non-prod | Dev, SIT, UAT, pre-prod and k6 use the stub adapter. Shadow traffic does not call Neev and does not create tickets |

**What "token" includes, so the budget is not gamed.** Input tokens include the system prefix (unless served from the context cache, in which case they are counted at the cache rate), the schema instruction, and the user content. Output tokens include any hidden reasoning the model emits — which is why reasoning models are not approved. Cached-prefix tokens are a separate line on the Neev invoice and are still inside `daily_inr`. Embedding tokens are counted even though they are off the request path. A failed call that the platform accepted is still usage; the gateway records it.

### 20.5 Application logging, traces and metrics

Cloud Logging bills bytes **stored**. A log excluded from every sink is not stored and is not billed. A log accepted by two buckets is billed twice. Emitting the line also costs CPU, so production turns the line off at the process, and exclusions are the second line of defence.

| Stream | Production rule | Retention |
|---|---|---|
| Health, liveness, readiness, startup probes | Not emitted; exclusion filter on the pod name and URL path as backstop | — |
| CQRS application logs | One INFO summary per request at the gateway (no body, no headers, no prompt). Downstream services log WARN and ERROR only. DEBUG is not compiled on in prod | 7 days, standard bucket, not Log Analytics |
| Success body, SQL text, Neev prompt, Neev completion | Never emitted. CI lint rejects `slog` fields named `prompt`, `completion`, `body`, `authorization` | — |
| Envoy / Istio access logs | 100 % of status ≥ 400; 1 % of 2xx. Filter at the mesh, not after ingestion | 7 days |
| GLB / Cloud Armor | Sample 1 % of allowed requests; 100 % of denied | 7 days |
| GKE system, kubelet, serial port | System-only components; serial-port logging off; no audit of every probe | Default, excluded where noisy |
| VPC flow logs | Disabled on the CQRS data subnet. Enabled, sampled at 0.1, on the egress subnet only, for forensics | 7 days |
| Cloud Trace | Parent-based 1 %, plus 100 % of errors and of requests where RCA ran. Tail-sampling at the collector drops the rest before export | 7 days |
| Custom metrics | Bounded labels only: `plane`, `module`, `status`, `op`, `tier`, `cache`. Customer id, correlation id, template free text and error strings are forbidden as labels (cardinality is a Monitoring bill) | 6 weeks (GCP default for custom metrics; no high-cardinality series) |
| Log-based metrics | Not used on high-volume streams. Rates come from Prometheus | — |
| Uptime checks | Few regional checks against `/ready`. Not one check per pod | — |

Drishti keeps the raw application logs of the 65+ services. CQRS does not add a second copy. Drishti's own exclusion and sampling policy (health checks, debug, static content, repeated warnings) remains the 40–60 % ingestion reduction in §13.2.

### 20.6 Data Access audit logs (production)

GCP Cloud Audit Logs have three classes:

| Class | Default | Billed? | CQRS production policy |
|---|---|---|---|
| Admin Activity | Always on | No | Keep. IAM, resource create/delete, setIamPolicy. Sink to a locked bucket, 400 days |
| System Event | Always on | No | Keep |
| Data Access (`DATA_READ`, `DATA_WRITE`, `ADMIN_READ`) | **Off** | **Yes, per sink that stores them** | Off for every CQRS workload service account. This is the control that matters at 2 crore logins |

**Why this is the production risk.** A `DATA_READ` entry is written for the read itself. Turned on for Cloud SQL, each CQRS `SELECT` becomes an audit event of a few kilobytes. At a few hundred queries per second that is tens of GB per day for one service, and across Cloud SQL, BigQuery jobs, Secret Manager accesses, KMS decrypts and Neev predict calls it overtakes the service bill. Copying those events into BigQuery then bills the bytes again on every FinOps query. Admin Activity already records who changed IAM and who created resources; it does not require `DATA_READ`.

| GCP service | `DATA_READ` | `DATA_WRITE` | Note |
|---|---|---|---|
| Cloud SQL | Off | Off for application DML | Schema and IAM changes are Admin Activity |
| BigQuery | Off for the projection workload SA | On for human principals only | Job history lives in `INFORMATION_SCHEMA.JOBS*`, which is the cost source. Do not also enable data-access logs for the same jobs |
| Secret Manager | Off for the accessor SA | Admin Activity covers secret versions | Secrets are mounted once via CSI and cached; pods must not call `AccessSecretVersion` per request |
| Cloud KMS | Off for the CMEK workload | Admin Activity covers key admin | Envelope-encrypted fields are not decrypted through an online KMS call per row on the hot path |
| Cloud Storage | Off for object reads | On for object delete | Template artefacts and audit archives |
| Pub/Sub | Off | Off | Volume |
| Neev / Vertex predict | Off | Off | A predict data-access log can contain the prompt. Token counts come from the API response metadata |
| IAM `ADMIN_READ` | Off for workloads | — | Human `getIamPolicy` may be logged; it is low volume |

**Sink design.** One copy of each kept event.

```mermaid
flowchart LR
    SRC["App · Envoy · GKE · GCP audit"] --> R["Logging router"]
    R --> DROP["Excluded: health, debug, workload DATA_READ, prompt bodies"]
    R --> APP["cqrs-app bucket · 7 days"]
    R --> ADM["cqrs-admin-activity bucket · 400 days · locked"]
    R --> NAR["cqrs-human-access bucket · human and break-glass only · 30 days then GCS Coldline"]
    DROP --> NB["Not stored · not billed"]
```

The `_Default` bucket excludes `logName:"cloudaudit.googleapis.com/data_access"` for principals matching `cqrs-*` workload service accounts, and excludes health and debug. The human-access bucket is an inclusion sink, not a second copy of application logs. It is exported to GCS for retention; it is not streamed into BigQuery.

**Break-glass.** A named group can enable `DATA_READ` for a single service for a maximum of 4 hours, with a ticket id stored in the exemption change. A budget alert at a few GB/day of data-access ingestion pages FinOps and Security and re-applies the exclusion if the window lapses.

**Drishti projects.** The same policy is a requirement on any project whose logs CQRS indirectly causes (RCA queries). Drishti may log BigQuery job metadata; it must not enable project-wide `DATA_READ` to investigate a customer error. CQRS already refuses to query raw logs (§DD-03), which is what keeps that volume off the customer path.

### 20.7 BigQuery and Cloud Logging query cost

Unchanged mechanisms, restated because they are part of the same bill:

| Mechanism | Rule |
|---|---|
| On-demand RCA only | C1–C7 and not F1–F7. Functional and known-fingerprint requests perform no log query |
| Summaries, not raw logs | CQRS projections read `cqrs_summary` output tables. Raw transaction and interface logs stay in Drishti |
| Partition and cluster | Partition by day, cluster by module / error code / correlation id / fingerprint. `require_partition_filter=true` |
| Partition expiry | Hot 30 days in BigQuery. Archive 90+ days as compressed objects in GCS. Expired partitions are dropped, not kept "just in case" |
| Byte cap | `maximum_bytes_billed` on every job. Dry-run first; the job is not submitted when the estimate exceeds the cap |
| No `SELECT *` | Projection SQL lists columns. CI check on the SQL directory |
| Incremental | 15-minute watermark. A rerun reprocesses the open window only |
| Slots | CQRS stays on on-demand with byte caps. A slot reservation, if the bank buys one, is owned by Drishti for raw-log workloads and is not duplicated for CQRS |
| Cache | Drishti TTL cache and a reads-per-minute limiter in front of any raw query. CQRS caches the Safe RCA object |
| Ad hoc queries | Analyst access uses a separate, small-quota project with its own `maximum_bytes_billed`. Production service accounts cannot run console queries |

Expected effect, as in the resolution-flow poster: exclusion filters 40–60 % less ingestion; partitioning and clustering 80–95 % less query bytes than an unpartitioned full scan; on-demand RCA removes the majority of queries entirely.

### 20.8 Platform, tickets, network, DR

| Line | Control |
|---|---|
| Pub/Sub | Payload cap 8 KB (ids and safe enums, never an RCA document). Message retention 1 day. One subscription per consumer. Filter on the subscription so a consumer is not delivered messages it discards. DLQ max-delivery-attempts 5; a DLQ older than 1 day alerts rather than retries forever |
| Redis | Values are small JSON (safe response, rate bucket, fingerprint window). Prompts and raw logs are not cached. `volatile-ttl` eviction. Memory sized to the working set plus 30 % headroom, reviewed when hit ratio or eviction rate moves |
| Cloud SQL | HA regional, not multi-region. PITR window and backup retention set to the compliance figure, not the product maximum. pgvector holds 768-d embeddings of sanitised chunks only; HNSW build runs off-peak. Rows store tokenised customer ids |
| GKE | Requests and limits set from the load test, not from defaults. Istio sidecar CPU/memory requested explicitly. Minimum replicas are the HA floor; maximum is the tested ceiling. Spot VMs allowed for learning and projections, not for gateway, intake or resolution. Committed-use discount covers the minimum replica floor only |
| GKE logs | Covered in §20.5. Node-pool serial logs off |
| Neev network | Private Service Connect or in-VPC endpoint. No Cloud NAT, no public IP. NAT is both a rupee cost and an egress path the allow-list forbids |
| CRM | Functional errors do not create cases. Dedup window per customer + fingerprint. During a banner, new ServiceNow incidents are not opened; the customer case links to the parent incident |
| Notification | v1 status is in-app poll plus the existing push channel. No SMS on routine ticket updates. Push is collapsed per customer per incident |
| DR | asia-south2 runs at minimum replicas. It does not receive customer traffic and does not call Neev until failover. Neev's own DR endpoint is the bank platform's responsibility and is not pre-warmed by CQRS synthetic paid calls |
| CMEK | Enabled on Cloud SQL, BigQuery, GCS, Pub/Sub. Key operations are not per-row online decrypts on the hot path |
| Environments | Dev/SIT/UAT do not ingest production logs and do not hold a production Neev key |

### 20.9 Load, shadow and test traffic

A 100k rps pre-prod test against production Neev would dominate the monthly token bill in minutes, and shadow traffic that creates tickets would dominate CRM cost.

| Activity | Neev | Tickets | Logs | BigQuery |
|---|---|---|---|---|
| Unit / contract tests | Stub | Stub | None | Emulator |
| k6 load test | Stub, asserted by the test (zero outbound calls) | Stub | Local collector | Not used |
| Pre-prod shadow | Stub | Not created | Sampled, separate project | Not used |
| Eval harness | Recorded Neev responses, or a non-prod Neev project with its own small budget | None | Non-prod | None |
| Production canary | Real Neev, inside the canary's share of the daily budget | Real, deduped | Production policy | Production policy |

### 20.10 Budgets, kill switches, FinOps

| Control | Setting |
|---|---|
| GCP budgets | Per project, alerting at 50 / 80 / 100 % of the monthly envelope, routed to FinOps and the CQRS on-call |
| Neev budget | Daily INR per channel (MB, NB) and a global ceiling. Automatic shed at 100 % (§20.4). The ceiling is a Phase-exit criterion, not a dashboard after go-live |
| Data-access budget | Alert when data-access ingestion exceeds the low GB/day ceiling; emergency exclusion is re-applied |
| BigQuery budget | Alert on daily bytes billed by jobs labelled `cqrs=projection` and, from Drishti, jobs labelled `cqrs=rca` |
| Logging budget | Alert on GB ingested per bucket |
| Unit-cost KPIs | INR per resolution; Neev INR per resolution; % of requests that called Neev; cache-hit ratio; data-access GB/day; BQ GiB per RCA; log GB per million requests |
| Labels | `cost-center=cqrs`, `env`, `service`, `channel` on GCP resources and on Neev calls, so MB and NB can be shown back separately |
| Billing export | Partitioned BigQuery dataset, queried with a partition filter and `maximum_bytes_billed`. The export is not scanned with `SELECT *` |
| Review | Weekly unit-cost review in Phase 1; monthly FinOps review thereafter. A prompt-version change that increases tokens/call by more than 15 % fails the release gate |
| Kill switches | `llm` (stop all Neev), `rca` (stop Safe API calls), `tickets`, per module, and global. Budget exhaustion engages the `llm` shed without waiting for a human |

### 20.11 Expected outcome

| Lever | Expected effect against the uncontrolled design |
|---|---|
| RCA gate | 80–95 % fewer BigQuery / Cloud Logging queries |
| Log exclusions plus not emitting success hops | 40–60 % less ingestion on the streams Drishti already filters; CQRS's own application volume is one summary line per request, not one line per hop |
| Data Access policy | Workload `DATA_READ` contribution ≈ 0 billed GB |
| Neev ladder, caps, caches, Tier S | Neev called on a small minority of an already small fraction of logins; no prompt storage; automatic shed |
| Ticket dedup and banner collapse | No functional-error cases; one parent incident per outage |
| Summary tables and 30-day hot retention | CQRS queries kilobytes to megabytes, not terabytes |

Vector storage stays in the gigabyte range (embeddings of sanitised chunks only). Postgres stores summaries, tickets and audit metadata, not logs.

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

Model Gateway is the only path to Neev AI Models (§10.16, §20.4). Prompt registry with versioning and approval. Evaluation gates before release: accuracy on the golden dataset, leak rate 0, refusal behaviour, latency, and tokens-per-call within 15 % of the approved baseline. Model cards and AI inventory entry. Periodic red-teaming (prompt injection via error messages and free text). A prompt that raises average tokens per call by more than 15 % fails the gate even when quality improves.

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
| R5 | Cost overrun (BigQuery, Logging, Data Access logs, Neev tokens) | Budget | §20 controls, automatic Neev shed, Data Access ceiling, FinOps review |
| R11 | Customer pays twice because the UI errored after a successful or pending debit | Financial loss, complaints | DD-17: status read first; pending and status-API failure force "do not pay again" |
| R12 | Dispute about what the customer was told | Regulatory | DD-18: frozen statement, grievance clock not reset by dedup |
| R6 | LLM hallucination | Wrong advice | Template-first, schema validation, no free generation for technical categories |
| R7 | Abuse / scripted traffic | Cost, DoS | Rate limits, fraud guard, device binding |
| R8 | Correlation ID missing from legacy flows | RCA impossible | Mandatory at SDK; backend propagation audit in Phase 0 |
| R9 | Business-rule drift between MB/NB and CQRS | Wrong functional guidance | Rules fetched from source of truth; versioned snapshots |
| R10 | Ownership ambiguity of sanitizer | Gaps at boundary | Joint ownership, schema contract tests, change control |

---

## 23. Assumptions, dependencies and open questions

**Assumptions (to validate in Phase 0):** the 2–5 % band, and therefore the 500 requests/s resolution target; the 100,000 requests/s figure is a banner-cache ceiling, not an agent target; correlation ID propagated end-to-end across 65+ services; Drishti can expose a Safe API with ≤ 2.5 s P95 for trigger-gated calls; CRM and ServiceNow APIs support idempotent creation and status webhooks; business-rule services expose read APIs; Neev AI Models is reachable on a private in-region endpoint with Tier S, Tier G and an embedding model, context-cache pricing, and server-side request logging that can be switched off; the share of logins that become a CQRS request is inside the 2–5 % band used in §20.2.

**Dependencies:** Drishti team (Safe API, fingerprints, summary tables); MB/NB app teams (SDK integration, failure-event hooks, consent UI); CRM & ServiceNow owners (adapters, categories, assignment groups); Security (reviews, DLP rules); Compliance/DPO (retention, consent); FinOps (budgets).

**Open questions:** final taxonomy of safe categories and message catalogue sign-off; thresholds per module (default 5 failures/2 min); HITL staffing and SLAs; languages for v1 beyond English/Hindi; whether NLI journey can reuse the catalogue without customer context; SLA for partner-bank status feeds; the Compliance-owned grievance TAT duration; the payment-status API's exact enum for deemed/pending UPI.

---

## 24. Phased rollout (capability-based)

Audience releases (DD-20) wrap the capability phases below. Release 1 (CRM) can ship capability 0 and 1, and capability 2 once Drishti and CRM are signed. Release 2 is the SDK, the custom UI, A2A, and `cqrs-notify`. It is the same engine.

| Phase | Scope | Exit criteria |
|---|---|---|
| 0 — Foundation | Correlation-ID audit; error catalogue and safe-message catalogue v1; Safe API contract plus stub; summary tables; `cqrs-api`, `cqrs-orchestrator`, `cqrs-agent`, `cqrs-mcp`, `cqrs-intent`, `cqrs-decision`, `cqrs-guidance` (templates only); CRM caller for a known error; HITL console skeleton; Neev stub on `cqrs-model-gateway`; Data Access exemptions; log-sink exclusions; transaction-status client with the DD-17 matrix | Leak tests green; P95 budgets met in pre-prod; catalogue approved; load test shows zero calls to production Neev; data-access ingestion within the ceiling; pending/unknown/status-down cases never set `shouldRetry` |
| 1 — Functional + known technical | Rules adapter inside `cqrs-decision`; fingerprint lookups; known-technical guidance; banner; feedback. SDK stays release 2 | ≥ 70 % functional self-resolution in the CRM pilot cohort; 0 leaks |
| 2 — Sanitised RCA + ticketing | RCA gate; Drishti Safe API live; CRM + SNOW orchestration with HITL; async path; dedup | Ticket accuracy ≥ 95 %; RCA bytes billed and Neev INR inside the daily ceilings |
| 3 — Learning + scale-out | Learning service; pattern promotion; multilingual; all modules; DR drill; Operations insights | SLOs met at full traffic; DR RTO/RPO proven |
| Roadmap | NLI journey; Variant 2 (Admin Portal persona); corrective actions via Action Registry; more channels | — |

---

## 25. Traceability matrix (requirements → components)

| Requirement | Components | Section |
|---|---|---|
| FR-01, FR-02 | SDK, cqrs-gateway, cqrs-intake | 10.1–10.3 |
| FR-03 | cqrs-intent, cqrs-rules, summary tables | 10.4 |
| FR-04, FR-05 | cqrs-orchestrator, cqrs-agent, cqrs-mcp, cqrs-guidance | 9.4, 10.5, 10.9 |
| FR-06 | cqrs-rca-gate | 10.6, 12 |
| FR-07 | Safe RCA client, drishti-safe-api | 10.7, 10.8, 14.1 |
| FR-08 | cqrs-explain, validators | 10.9, 15.2 |
| FR-09–FR-12 | cqrs-ticket, CRM/SNOW adapters, banner | 10.11, 14.2–14.3 |
| FR-13, FR-14 | cqrs-learning, cqrs-knowledge | 10.12–10.13 |
| FR-15, FR-16, FR-18 | cqrs-admin, HITL | 10.14, 21.3 |
| FR-17, FR-22 | templates, locale fallback, human path | 10.9, 11.9 |
| FR-19 | transaction-status client, response composer | 11.7 |
| FR-20, FR-21 | frozen statement, CRM read, grievance clock | 11.8, 16.1 |
| NFR-01–NFR-04 | stateless services, Redis, HPA, async | 17 |
| NFR-05, NFR-06 | security zones, sanitizer, residency | 15, 16 |
| NFR-07 | cost controls, Neev token ladder, Data Access policy | 10.16, 13.2, 20 |
| NFR-08 | observability | 18 |
| NFR-09 | DR topology | 17.4, 19 |
| NFR-10, NFR-11 | audit, decision trace, frozen statement | 15.2, 11.8, 21 |
| NFR-12 | locale fallback, SDK text rendering | 11.9 |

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
| MONEY / SUCCEEDED | "Your payment was successful." | None. Open the receipt. | No |
| MONEY / PENDING_UNKNOWN | "We are still confirming this payment. Please do not pay again." | Open payment status. Do not start a new payment. | No, unless the customer raises a complaint |
| MONEY / REVERSED | "This payment was reversed." | None. | No |
| UNKNOWN_TECHNICAL / GENERIC | "We're creating a support ticket for your issue. We'll notify you once resolved." | — | Yes |

Retry sentences elsewhere in this catalogue apply only when `moneyMovement=NOT_DEBITED`. Pending, unknown and status-API failure use `MONEY / PENDING_UNKNOWN`.

## Appendix B — Forbidden terms (never in customer output or tickets)

"downstream dependency failure", "CrashLoopBackOff", "config map missing"/"ConfigMap", "Aerospike key expired", "HTTP 503 LB backend unhealthy", pod/namespace/cluster/deployment names, service identifiers, stack traces, SQL, file paths, function names, internal hostnames/IPs, repo names, CI/CD terms, cost figures, Kubernetes/Istio/NGINX terms, internal ticket fields. Maintained as a versioned list plus regex patterns generated from the service registry (LLD §10.6).

## Appendix C — Glossary

See §4. Additional: **Summary tables** — `error_summary`, `error_fingerprint`/`fingerprint_summary`, `module_failure_rollup`, `partner_bank_status`, `service_health_summary`, `kubernetes_status` (sanitised flags), `correlation_lookup`. **T-1/T-2/T-3** — Redis / PostgreSQL / BigQuery tiers.

## Appendix D — Final guarantee (FACT R-03)

This architecture keeps all internal content private, makes Drishti reusable, makes CQRS customer-safe, enables 5.5 crore users, handles massive logs from MB/NB, supports CRM/SNOW automatically, provides instant customer resolution and ensures bank security and compliance.
