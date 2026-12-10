# Ask Now

Ask Now is the agentic RAG that answers a **general query** for a logged-in Mobile Banking or Net Banking customer. It explains a product, a screen, a limit, a fee rule, or a known pattern, and it cites the approved passage it used. It does not move money, retry a payment, or open a second model platform.

The concept note calls this the generic logged-in assistant. The HLD calls the free-text path Ask CQR. Both are this service.

The planning sheet photographed in November 2026 uses the same words for a different system. That AskNow is an existing DID product, and the sheet says it is not a feasible entry for CQR. This document is the new general-query path. MVP-1 on that sheet enters through the Admin portal for the DBQ team, not through the DID product.

## What was checked

| Source | What it contributes |
|---|---|
| Concept note `1000431061.pdf`, current process | Customer, branch, virtual care, CRM, DSQ, Level 1, Level 2, Level 3, SRE, Customer Success. Most functional cases stop at Level 1. Technical cases and bugs go deeper. |
| Concept note, proposed capabilities | Logged-in journey is the priority. Coverage of MB and NB modules. Detect a query that belongs to another bank product. Draft a complaint with evidence. Proactive help on the journey. Deep links. Plug-in modules. Release awareness. Actions the customer can take. Instant answers from logs, behaviour, and past patterns. FAQ, JIRA notes, CRM cases, profile, device metadata, complaint patterns, backend logs. Context held across MB, NB, contact centre, CRM, and branch. Voice and vernacular. Like or dislike. CRM case id when unresolved. |
| Concept note, photographed architecture | Logged-in session into a CQRS frontend, common identity, `cqrs-api` with a kill switch, request orchestrator, admin, Pub/Sub, operational database, indexer, projections, notify, learning. AI Banking joins by A2A. |
| `CQRS-HLD.md` §10.4, §10.5, §10.12, §10.16 | Free text is Ask CQR. Catalogue, rules, fingerprint, then a small classifier, then Neev only on a miss. Knowledge retrieval is one logical role. pgvector stores sanitised chunks only. Neev is called only by `cqrs-model-gateway`. |
| `CQRS-MCP-Microservice-Architecture.md` | One agent, one MCP server, tools owned by services. The agent has no database, Drishti, or Neev credential. Three iterations. One chat call. |
| `CQRS-Service-Guide.md` U1–U18 | General guidance, known pattern, frozen sentence, complaint, out of scope, low confidence, kill switch, thumbs-down. |
| `CQRS-E2E-Architecture.md`, `CQRS-Agent-Service-Topology.md` | Payment status before advice. Origination stays in other apps. Phase 1 caller is CRM. Phase 2 adds the assistant in the apps and the AI Banking orchestrator. |

Two concept-note wishes are drawn as boundaries, because the HLD and the service guide already decided them:

- Self-healing that retries a payment, refreshes a cache, or changes a limit is not a CQR action. Ask Now explains and deep-links. The product app performs the action.
- Jira is not a live tool. A release note enters the corpus only after a person approves the chunk.

## How a general question moves

```mermaid
flowchart TB
  subgraph callers [Callers]
    MB["Mobile Banking popup<br/>logged in, priority"]
    NB["Net Banking popup<br/>logged in, priority"]
    CRM["CRM staff<br/>release 1"]
    AIB["AI Banking orchestrator<br/>A2A, release 2"]
  end

  ID["Logged-in session<br/>MB or NB product<br/>non-logged-in is later"]
  API["cqrs-api<br/>auth, product, rate limit, kill switch"]
  ORCH["cqrs-orchestrator<br/>mask, dedup, frozen sentence<br/>deadline of 3 iterations"]

  subgraph agentbox [One agent]
    AG["cqrs-agent<br/>plan, act, observe<br/>no database and no model key"]
    MCP["cqrs-mcp<br/>the only tool door<br/>allow-list and timeout"]
  end

  subgraph ask [Ask Now tools, one iteration in parallel]
    CL["classify_issue<br/>general, functional, technical,<br/>or another product"]
    KN["search_known_pattern<br/>approved FAQ, runbook,<br/>redacted past resolution"]
    CX["get_context<br/>profile, screen, holdings<br/>reads only"]
    GD["guidance<br/>template, deep link,<br/>locale"]
  end

  DEC{"decide<br/>rules, no model"}

  ANS["Answer<br/>cited passage plus deep link"]
  CASE["Unresolved or complaint<br/>CRM case id<br/>ServiceNow only if ITSM"]
  PAY["Payment or technical failure<br/>leaves Ask Now<br/>status, then evidence gate"]
  OOS["FD, RD, loan, card origination<br/>OUT_OF_SCOPE<br/>back to AI Banking"]

  subgraph corpus [Knowledge, off the deadline]
    SRC["FAQ, approved release notes,<br/>redacted CRM resolutions"]
    IDX["cqrs-indexer<br/>content hash, batch embed"]
    VEC["pgvector inside cqrs-knowledge"]
    HITL["cqrs-learning<br/>thumbs-down and promotion<br/>a person approves a new chunk"]
  end

  GW["cqrs-model-gateway<br/>the only Neev caller"]
  NEEV["Neev<br/>classify on a miss,<br/>paraphrase an approved sentence,<br/>batch embeddings"]

  MB --> ID
  NB --> ID
  CRM --> API
  ID --> API
  AIB -->|"general query"| ORCH
  API --> ORCH
  ORCH --> AG
  AG --> MCP
  MCP --> CL
  MCP --> KN
  MCP --> CX
  MCP --> GD
  CL --> DEC
  KN --> DEC
  CX --> DEC
  DEC -->|"general, and a span matches"| GD
  GD --> ANS
  DEC -->|"no safe span, or the customer asks to complain"| CASE
  DEC -->|"debit, credit, or a known technical fault"| PAY
  DEC -->|"another product"| OOS
  OOS --> AIB
  SRC --> IDX --> GW
  GW --> NEEV
  IDX --> VEC
  VEC --> KN
  HITL --> SRC
  GD -.->|"only if the template flag is on"| GW
  CL -.->|"only if catalogue, rules, and fingerprint miss"| GW
```

Solid arrows are the request. Dotted arrows are the rare model call or the batch index. AI Banking has one relationship, into the orchestrator, and only in release 2.

## What each capability becomes

| Concept-note capability | Where it lives |
|---|---|
| Logged-in journey first | Session is required. Non-logged-in troubleshooting stays future scope. |
| Every MB and NB module | Intent catalogue: UPI, IMPS, NEFT, RTGS, cards, bill pay, login, fund transfer, standing instructions, general query, complaint. |
| Query about another product | `decide` returns `OUT_OF_SCOPE`. AI Banking routes FD, RD, deposits, statements, home loan, and card origination. |
| Complaint with evidence | `cqrs-tickets` writes a masked summary, references, and device metadata. Delivery is an outbox, after the answer. |
| Popup on a failed journey | The app opens Ask Now with the screen and the error code. Ask Now does not watch the journey itself. |
| Deep link | `cqrs-guidance` returns the screen id. The app navigates. |
| Plug-in modules | Admin publishes the tool allow-list and the catalogue. Last published config remains if admin is down. |
| Release awareness | An approved release note is indexed. The agent does not read Jira. |
| Take an action | Deep link into the product app. CQR does not change a limit, a profile, a card, or a payment. |
| Instant answer | Catalogue and vector hit on the request. Raw logs are not retrieved for a general question. |
| Multi-source corpus | FAQ, approved runbooks, redacted resolutions, fingerprints. Profile and device come from `get_context`, not from the vector store. |
| Same context on every channel | One case, one frozen sentence, read by CRM and the apps. |
| Voice and vernacular | Approved templates carry the locale. Speech stays in the channel. |
| Like or dislike | `cqrs-learning`. A thumbs-down does not change the sentence already shown. |
| Unresolved | CRM case id on screen. The grievance clock starts once. |
| Kill switch | `cqrs-api` returns the standard error and the complaint link. No partial ticket. |

## What a general question does not do

A question about a debit, a credit, or a technical fault is classified and then leaves this path. Status is read before any advice. `get_safe_rca` runs only when `decide` sets `run=true`, and Drishti returns a sanitised category. That path is the payment investigation, not Ask Now.

The customer sees the answer, a deep link, or a case id. The customer does not see a pod name, a service name, a stack trace, or a raw log. A later, better template does not rewrite the sentence already committed.
