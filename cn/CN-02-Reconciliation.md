# Reconciliation

The prior design (HLD v1.4 and the notes that follow it) and the prototype answer the same product question and disagree in a handful of places. This file records the disposition of each disagreement. DD-01 through DD-21 remain the decisions of the prior design. CN-D01 through CN-D14 in [CN-00-Index.md](CN-00-Index.md) are the decisions added here.

A disposition is one of: **kept**, **added**, **tightened**, **re-scoped**. "Tightened" means the prototype shows the behaviour and this design keeps it inside a control the prototype already demonstrates on a neighbouring journey, or inside a control the prior design already requires for a bank.

## 1. What is kept from the prior design

These are already correct for the prototype, and the prototype's own script depends on them.

| Prior decision | Why the prototype still needs it |
|---|---|
| DD-01, DD-02, DD-03 | Capability 8 and 9 ask for logs. The reasoning panel shows a code, a class, and a safe sentence. It does not show a stack trace. Drishti keeps the raw log. CQR receives a safe object or nothing. |
| DD-04 | The phone reads. The ops console and the ticket write. They scale apart. The investigation path is 7,000 tickets a month. The read path is whatever the channels emit. |
| DD-05, DD-09 | Six of the seven journeys finish with `tickets: 0`. A functional explanation does not open an investigation. Unknown or severe technical work does. |
| DD-06, DD-11, DD-15, DD-19, DD-21 | The agent proposes. Neev is reached from one gateway. The agent holds no database, Drishti, or Neev credential. One MCP server. The gate stays inside `cqrs-decision`. |
| DD-07 | Go for every CQR service. The brief names Go. |
| DD-08 | pgvector stays. The brief names PostgreSQL. A second vector database is not required by the prototype. |
| DD-10, DD-13, DD-14, DD-18 | The ticket carries a safe summary and a correlation id. Low confidence waits for a person. The sentence that was shown does not change later. |
| DD-12 | The same fingerprint must not run a second RCA while the customer is still in the session, and must not run one per ticket when a parent incident already exists. |
| DD-16 | Workload data-read audit logs stay off. Admin activity logs stay on. At 1.7 crore logins a day, an audit row per read costs more than the read. |
| DD-17 | Journey 6 tells the customer a UPI debit is pending and not to treat it as failed. A second payment is not offered. |
| DD-20 | Staff before the full customer base. The ops console and CRM are the first callers. The phone is the same engine later. |
| P1–P10 | Unchanged. P3 (deterministic before generative) is what makes journey 4 safe: the paste parser is code. |

The service list in the MCP note is kept. This refinement does not add a deployable for each box on the older poster. New behaviour is a tool, a table, or a worker inside a service that already has that reason to exist. The one change of platform is the hot key-value tier (CN-D02).

## 2. What the prototype adds, which the prior design did not specify

| Prototype element | Where it now lives |
|---|---|
| Nine capabilities as the product definition | [CN-03-Target-Architecture.md](CN-03-Target-Architecture.md) and the traceability matrix |
| Twelve-module registry with a switch and no release | `cqrs-admin`, read from Aerospike on the request |
| Proactive intervention on failure, decline, and repeated MPIN, once per session | Channel event into `cqrs-api`, nudge policy in `cqrs-decision` |
| "Not our product" as a first-class outcome, with a misroute counter | `classify_issue` outcome `NOT_OURS`, no ServiceNow write |
| Safe paste on the payee field | Deterministic scan in front of the agent (CN-D06) |
| Live workflow rule, edited in ops, read by the journey | Rule row in PostgreSQL, projection in Aerospike |
| Error intelligence: cluster, draft, approve, live | Learning plane, [CN-10-Ops-Auto-RCA.md](CN-10-Ops-Auto-RCA.md) |
| Use-case builder from plain language, with test conversations and two approvers | Staff path through Neev, then maker-checker |
| 10 percent, then 48 hours, then 100 percent if containment holds | Orchestrator reads the cohort from the published use case |
| JIRA read, propose, product owner or tech lead approves | Learning plane (CN-D05) |
| Pause one use case or one module without a release | Admin command, Aerospike generation |
| Fraud report as a ticket while the session still resolves | Command plane, journey 5 |
| Watch a pending payment and open a dispute only if the scheme window expires | Scheduled command, journey 6 |
| Known-defect answer that points at a release and offers a workaround | Approved defect record, journey 3 |
| Device-risk flags used at app open, including before login | Context, from the edge the app already has. CQR does not ship a scanner |
| Auto RCA attached to the investigation ticket | Async job on the ticket outbox (CN-D09). The brief requires this. The prototype's unknown cluster is the same shape |

## 3. Conflicts, and how each one is closed

### 3.1 Volume

| | |
|---|---|
| Prior | 5 crore customers, 2 crore daily logins, and a help-path design point of 10 lakh resolutions a day taken from an assumed 2–5 percent of logins. |
| Now | 5.5 crore customers, 1.7 crore daily logins, 7,000 investigation tickets a month. |
| Disposition | **Re-scoped.** CN-D01. The 2–5 percent band is not in the prototype or the brief. [CN-08-Scale-Cost-Logging.md](CN-08-Scale-Cost-Logging.md) publishes the arithmetic of the given numbers and a sensitivity table that is labelled as sensitivity. The investigation path is sized from 7,000 a month. The resolution path is elastic and sheds. It is not sized by multiplying logins by an unmeasured rate. |

### 3.2 Redis

| | |
|---|---|
| Prior | Memorystore Redis for banner, rate limit, fingerprint cache, health snapshot, idempotency support. |
| Now | The brief names Aerospike. |
| Disposition | **Re-scoped.** CN-D02. Every Redis responsibility in the prior design moves to an Aerospike set. PostgreSQL is unchanged. Running both stores would add a failure domain the brief did not ask for. |

### 3.3 Scope of modules

| | |
|---|---|
| Prior scope-workbook note | FD, RD, loan, statement, and card origination described as out of scope for the first customer drop. |
| Prototype | Capability 1 lists loans, deposits, investments, statements, and cards. Journey 3 is statements. Journey 7 is a card control. Loans, deposits, and investments have no script. |
| Disposition | **Re-scoped.** CN-D03. The module exists in the registry. It answers customers only after an approved use case. Statements and cards are specified by journeys, so they are eligible for the first logged-in drop. Loans, deposits, and investments stay off until a use case is written and approved. Card origination and "open an FD" remain `OUT_OF_SCOPE` for this engine: they are product journeys owned by other agents. The prototype never scripts them. AI Banking keeps routing those, as DD-20 and the service guide already say. |

### 3.4 Actions that look like writes

| | |
|---|---|
| Prior | DD-06. The model proposes and does not execute. No core-banking write. The scope-workbook note had set aside "self-healing that changes a limit". |
| Prototype capability 7 | Manage limits, update profile, registration, add a payee, manage cards, log a complaint. Journey 7's toast says the switch was turned on from the chat. |
| What the script actually does on the credential and money journeys | Journey 1 opens the existing MPIN reset with the debit card pre-selected. The customer enters OTP and the new MPIN on that screen. Journey 2 opens UPI with the payee pre-filled. The customer enters the UPI PIN. Journey 4 fills three validated fields and the customer still confirms with OTP. Journey 5 opens an uninstall route and files a fraud report the customer accepted. |
| Disposition | **Tightened.** CN-D04. The production action is the route id and the prefill. Journey 7's proposed window (seven days, a rupee cap, an auto-off date) is prefill on the card-control screen the channel already owns. The channel's step-up commits it. The chat is not an authenticator. Email-statement is specified in [CN-09-Journeys.md](CN-09-Journeys.md) as a command only when the statement service accepts an on-behalf-of call to the registered email; otherwise it is the same deep link. There is no MCP tool that posts a payment, sets a limit, or changes a card control. |

### 3.5 JIRA on the request

| | |
|---|---|
| Prior scope-workbook note | A live JIRA connection was listed among the items the architecture had declined. |
| Prototype capability 6 | The agent reads sprint tickets and release notes and proposes knowledge updates. Journey 3 answers from a known defect key. |
| Disposition | **Tightened.** CN-D05. JIRA is polled off the request by the learning plane. The customer path reads the approved defect row in PostgreSQL. A JIRA outage does not add latency to a payment explanation. Customer complaints still go to CRM. IT investigation still goes to ServiceNow. JIRA remains the engineering system. |

### 3.6 Logs inside the model

| | |
|---|---|
| Prior | Neev never sees a raw log. Sanitiser sits in Drishti. |
| Prototype | "Pull logs" is step 2 of the loop, and capability 9 names MB/NB back-end logs as a source. |
| Disposition | **Tightened.** The source is real. The consumer of the raw bytes is Drishti. The reasoning trail's `logs` lamp means "a safe object that was derived from logs", which is what the panel actually prints: an error code, a timeout, a class. The customer sentence is a template. |

### 3.7 Open chat

| | |
|---|---|
| Prior service guide | Four customer-visible outcomes, not an open chat. |
| Prototype | A sheet with turns, chips, and an input whose placeholder is "Ask anything". In the phone renderer that input is disabled. Progress is by tapping the primary chip. |
| Disposition | **Tightened.** The customer surface is the guided sheet: one frozen sentence, chips from the allow-list, and a route. A typed question is accepted on the Ask entry, length-capped and masked, and it comes back as one of the closed outcomes in [CN-03-Target-Architecture.md](CN-03-Target-Architecture.md). The typed text is not a tool conversation the customer can steer. |

### 3.8 CRM write on a self-resolved journey

| | |
|---|---|
| Prototype journey 1 | "Logged to CRM as self-resolved so the pattern keeps improving", and `tickets: 0`. |
| Prior DD-09 and DD-18 | A functional answer does not open a complaint. The grievance clock starts once, and only for a complaint. |
| Disposition | **Tightened.** CN-D10. The learning record is mandatory. A CRM case is not. If CRM exposes a non-grievance interaction type, the orchestrator may write that type with the frozen sentence and the correlation id. If CRM does not expose that type, the record stays in CQR. The clock does not start. This is a confirmation for the CRM owner, listed in [CN-12-Traceability-and-Validation.md](CN-12-Traceability-and-Validation.md). |

### 3.9 Pre-login

| | |
|---|---|
| Prior | Non-logged-in is a later drop, with no profile and no payment status. |
| Prototype | "Logged-in users first, then pre-login." Login and security are tagged for both sessions. Journey 5 runs on the blocked screen before the customer is in. |
| Disposition | **Kept, with the prototype's order.** The first customer drop is logged-in. Pre-login is the security module and the login-failure module, and only for answers that do not need a profile, a holding, or a payment status. Journey 5's device flags and the one safety question qualify. A pre-login request that needs a holding is asked to finish login. |

### 3.10 Who approves, and the confidence bar

| | |
|---|---|
| Prior | Maker-checker. The drafter cannot approve a template, the catalogue, the tool list, a banner, or the kill switch. |
| Prototype | Product owner approves a cluster. Product owner or tech lead approves a JIRA knowledge proposal. Use-case approvers are MB Product Owner and Risk and Compliance. Below 60, a person classifies. |
| Disposition | **Added.** CN-D08. The prior maker-checker roles stay (operator drafts, approver publishes, auditor reads). The prototype names the business approvers on top of those roles. A person who drafted the use case does not approve it. Risk and Compliance is required on any use case the builder has flagged as money. The numeric bar of 60 is the prototype's bar and is kept. |

### 3.11 Rollout

| | |
|---|---|
| Prototype | 10 percent, then 100 percent after 48 hours if containment is at or above 60 percent and complaints do not spike. |
| Prior | Roll out by module and by a small percentage. The spike percentage was not defined. |
| Disposition | **Added.** CN-D07. Containment means the case resolved in session and no complaint was opened. The complaint-spike comparison is against that module's baseline rate. The multiple that counts as a spike is set by product before the first use case is published. It is a configuration value, not a number invented in this file. |

## 4. Disposition of the older "declined" list

The scope-workbook guide listed items the concept note had asked for and the architecture had declined. The HTML is the concept note this refinement uses. Each item is closed again, against the HTML.

| Earlier exclusion | Disposition against the HTML |
|---|---|
| Custom RCA engine that reads logs | Still excluded. Drishti reads logs. CQR attaches the safe object to the ticket. |
| Train a model on historical logs | Still excluded. Approved, redacted chunks are embedded through Neev. A person approves a chunk before it can be retrieved. |
| Self-healing that retries a payment or changes a limit by itself | Still excluded as an agent write. The customer completes the existing channel journey from a prefilled route. |
| Live JIRA on the customer path | Still excluded. JIRA is the learning-plane poll. |
| A second model platform | Still excluded. Neev chat and Neev embeddings, through `cqrs-model-gateway`. |
| Integrate the existing AskNow DID product | Still excluded. The assist module is the new surface. The name "Ask" in the sheet is the typed entry of this product. |

## 5. What this refinement refuses to invent

| Not in the sources | How the design treats it |
|---|---|
| Help requests per day | Not a capacity fact. Sensitivity only, in CN-08. |
| Peak-hour multiplier | Not a capacity fact. The shed and the banner cache exist so an unmeasured peak has a defined failure mode. |
| Production values for cooling hours and rupee caps | Stored as an approved rule. The seed in the HTML is a fixture. |
| A complaint-spike percentage | A product setting, required before publish. |
| Whether CRM has a non-grievance interaction type | An owner confirmation, CN-D10. |
| That Neev discards prompts and does not train on them | Still an open confirmation from the Neev owner, carried forward from the scale validation. The gateway is built so that CQR does not store the prompt either way. |
| AnyDesk detection implemented inside CQR | The channel or the existing device-risk engine supplies flags. If the flags are absent, journey 5 still asks the safety question, which the script already does. |
