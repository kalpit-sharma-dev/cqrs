# Guide for the CQR scope workbook

Reviewed the two-page workbook photographed as `cqr 1.pdf` (sheets **HL-Overall scope for CQR** and **Prerequisites**) against the concept note `1000431061.pdf` and the design on `kalpit/cqrs-mcp-microservice-hld-d8bb`, including HLD v1.4, the service guide, and the architecture diagram.

The workbook is a planning sheet. It is not yet a build scope the team can hand to ISG. The direction is right: logged-in first, a staff portal before the customer apps, templates, a knowledge base, CRM, Keycloak, PII, guardrails, and a control review before customers. Several rows contradict the concept note or the architecture, and three named tabs are not in the PDF.

## 1. Fix the name before anything else

Row 6 says integration with the existing **AskNow** is not feasible because AskNow is a DID product. SmartNow is only a similar CRM pattern. The Admin portal is the proposed first entry for the DBQ team.

This repository uses "Ask Now" for a different thing: the new general-query RAG inside CQR (the concept note's generic logged-in assistant, the HLD's Ask CQR). Those two must not stay under one name.

Add a glossary row on the scope sheet:

| Name on the sheet | What it is | In MVP-1? |
|---|---|---|
| AskNow (existing) | DID product already in the bank | No. Do not integrate |
| SmartNow | Existing pattern with a CRM-style flow | Reference only |
| Admin portal | Staff UI for the DBQ team, on Keycloak | Yes. First caller |
| Ask CQR | New assistant: general query and failed-journey help | The engine. Customer apps come after the admin portal is proven |

## 2. What is already right

Keep these. They match the concept note and the branch.

- Logged-in before non-logged-in. The concept note marks the logged-in journey as the priority. Non-logged-in stays a later drop.
- First users are staff (DBQ on the Admin portal), not 2 crore logins. The architecture sizes the agent for help requests, not for every login.
- Five, then ten, common issues rather than every module on day one.
- Response templates, a knowledge base, a customer-profile read, CRM create, and CRM status enquiry.
- Keycloak for the session. CQR must not invent a second login.
- PII handling, guardrails, security testing, and performance testing as exit criteria.
- Control reviews before customer traffic: AppSec, PCI DSS, DPIA, compliance, IS audit, and an AI council looking at evaluation scores.
- CUG, then DBQ staff, then customers. Notification, speech, and extra languages are later.

## 3. Rows that should change

| Row in the PDF | Problem | Change the cell to |
|---|---|---|
| MVP-1 "basic RCA" and "Design custom RCA engine" | A custom engine that reads logs is the design the HLD rejected. Drishti already holds the logs. CQR receives a safe category only after a gate. | MVP-1 RCA is the catalogue, the business rule, the known pattern, and a payment-status read. Drishti Safe API is MVP-2, and only when the gate says run. |
| "Build KB model to store data" and MVP-2 "Train model using historical logs" | Training on historical logs pulls raw logs and customer text into a model. The branch stores sanitised, human-approved chunks in pgvector and calls Neev only through the model gateway. | "Approved knowledge: FAQ, runbooks, and redacted resolutions. A person approves a chunk before it can be retrieved. No training on raw logs." |
| "Integration with existing logs (interface, application, latency)" as an MVP-1 task | That puts log access on the foundation path. | Delete it from MVP-1. Replace with "read payment status and the published health snapshot." Log evidence stays behind Drishti in MVP-2. |
| "MCP session management" | MCP is not a user session. Keycloak is. | Split the row. Keycloak: staff and, later, the channel JWT. MCP: one tool door between the agent and the services, mutual TLS, no customer session. |
| "Implement authentication" and "Role base access" under MVP-2 | MVP-1 already reads a customer profile and creates a CRM complaint. A bank cannot do that before auth and roles. | Move both to MVP-1 exit criteria. Roles: operator drafts, approver publishes, auditor reads. The drafter cannot approve a template, the catalogue, the tool list, a banner, or the kill switch. |
| "CRM API integration — Create to auto log complaints" | Unconditional auto-log will open a complaint for a balance explanation and can start the grievance clock twice. | Auto-log only when the decision says ticket, or the customer asks to complain. A functional answer does not ticket. The same case returns the original reference. Low confidence waits for a person. |
| "Preserve conversation history" | A stored chat transcript is a PII store the design does not want. | Store the case, the masked question, and the exact sentence shown. Do not keep a free transcript. The same sentence is what CRM reads later. |
| MVP-2 on the scope sheet versus MVP-2 on the milestone sheet | The scope sheet says smart RCA for MB and NB queries. The milestone sheet says pre-login, February to May 2027. Same label, two scopes. | Rename. Scope-sheet MVP-2 becomes "Smart RCA for logged-in MB and NB." Milestone MVP-2 becomes "Non-logged-in," matching scope-sheet MVP-3. |
| "Plug in with Net & Mobile Banking" under non-logged-in | The plug-in is the logged-in app. Non-logged-in has no profile and no payment status. | Move the plug-in to its own drop, after the admin portal. Leave non-logged-in as a separate drop with no account read. |
| Customer rollout NB on 24 Feb 2027 and MB on 25 Feb 2027, inside MVP-1 | The scope sheet puts the app plug-in in a later MVP, and one day per channel is not a rollout for 5 crore customers. Production setup also ends on 18 Feb, the same day as CUG. | Keep 18 Feb as DBQ staff on the admin portal. Move NB and MB customer rollout to the plug-in drop. Roll out by module and by a small percentage, not as a one-day flip. Finish production setup before CUG, not on the same day. |
| "Develop agent variant" marked WIP with a start of 5 Dec 2026 | The start date is still in the future relative to 23 Nov 2026. | Status should be Not started until that date, or the date should move. |
| MVP-2 "Implement NLP model with sub-categories" and "Prompts refinement" | A new model beside Neev is out of the architecture. Sub-category belongs in the catalogue. | "Extend the issue catalogue and the templates. Neev is called only on a miss, through the model gateway, and a budget breach serves the template." |

## 4. What the concept note requires and the sheet does not mention

Add these as rows. They are already decided in the branch. Leaving them off the sheet is how a later build reintroduces them as "small" scope.

| Add to | Row to add | Why |
|---|---|---|
| MVP-1 outcomes | Four answers only: a rule explanation, a known-pattern explanation, "do not pay again," or a CRM reference | This is what the person sees. The UI and the Figma must show these four, not an open chat. |
| MVP-1 | Payment status before any retry sentence. Pending, unknown, reversed, or a failed status read never says "pay again" | Concept note wants fewer repeat payments. The July 2017 limited-liability position depends on not pushing a second debit. |
| MVP-1 | Out of scope: FD, RD, loan, statement, card origination. Return the journey. Do not answer it | The concept note requires detecting a query that is not an MB/NB servicing issue. |
| MVP-1 | Kill switch and outage banner. The switch returns the complaint link and writes no case | "Blackout" on the sheet should use these two names. |
| MVP-1 | Deep link is a route id the channel already owns | Concept note. The model must not invent a URL. In the admin portal this can be a screen name for the staff member. |
| MVP-1 | Correlation id required. No id, no resolve | Without it, later RCA cannot be joined to the journey. |
| MVP-2 | One safe-RCA call, Drishti only, fail closed if the sanitiser rejects the text | Replaces "custom RCA engine" and "train on logs." |
| MVP-2 | ServiceNow only for an IT incident, asynchronously, with no stack trace in the payload | The branch has ServiceNow. The sheet has only CRM. Both are needed, for different cases. |
| Later drop | Like or dislike. A person approves any new knowledge chunk. The sentence already shown does not change | Concept note feedback loop, without rewriting history. |
| Not in any MVP | Self-healing that retries a payment, refreshes a cache, or changes a limit. A live Jira connection. A second model platform | The concept note asked for these. The architecture declined them. Write the exclusion on the sheet so it is not re-added in MVP-4. |
| Scale, on the NFR block | 5 crore customers, 2 crore logins a day. A login does not call CQR. Help path sized at 500 requests/s. Banner cache is the only 100,000 request/s path | Otherwise performance testing will load the agent as if every login opened it. |

## 5. Sheets missing from the PDF

The tabs **Planned Integrations**, **Required API Integrations**, and **Control function review plan** are named and not in the photograph. Add the rows below so the review is against a list.

### Required API integrations

| System | MVP | Direction | Rule |
|---|---|---|---|
| Keycloak | 1 | Read the existing session | Admin portal uses staff SSO. Later, the apps pass the channel token. No second login |
| Party / customer profile | 1 | Read | Only the customer on the case. Mask before the model |
| Payment status and rules | 1 | Read | Before any retry advice. No payment command |
| CRM create and CRM enquiry | 1 | Write and read | Idempotent. Masked summary. Original case on a repeat |
| Drishti Safe API | 2 | Read | Only after the gate. One call. Safe category only |
| Neev, via the model gateway | 1, rare | Read | Classify on a miss. Embeddings in batch. Not on the admin hot path by default |
| ServiceNow | 2 | Write, async | IT incidents only |
| Bank notification API | 4 | Write | The `cqrs-notify` drop. Dark until then |
| Health snapshot | 1 | Read Redis | Filled off the request. No pod names |

### Control-function review plan

The milestone gives this review 28 Jan to 2 Feb 2027. The sheet should name the pass condition, or the review is a meeting with no exit.

| Review | Pass condition |
|---|---|
| AppSec | A token for customer A cannot read customer B. A customer id in the body is ignored. Prompt text that says "ignore instructions" does not change the tool or the grade |
| PCI DSS | No full card number, CVV, OTP, or MPIN in the case, the prompt, the embedding, or the CRM payload |
| DPIA | Purpose is the customer's own issue. Erasure tokenises direct identifiers and does not rewrite the sentence already shown |
| Compliance | Grievance clock starts once. The due time is the number Compliance sets. A functional answer does not open a complaint |
| IS audit | Admin changes are maker-checker. Break-glass is time-bound and pages the SOC |
| Functional | The payment matrix: success, not debited, reversed, pending, unknown, status down. Only "not debited" may say retry |
| AI council | The scores in the next section, from the CUG, before NB and MB customers |
| Performance | 1,000 requests/s through the help path, and 100,000 requests/s on the banner cache with zero calls to the agent, Neev, or payment status |
| DR | A drill records recovery against the proposed 5 minute point and 30 minute time. Not a substitute for the control review, and not currently dated |

SIT is two days and UAT is two days. That is enough only if the rows above are a checklist with pass or fail, not if the team hopes to discover the cases during the window. Add the checklist to the control tab and point the SIT and UAT rows at it.

## 6. What the AI council should be shown

The milestone says approval is "based on AI EVAL metrics" and never defines them. Use these. Do not use BLEU or a similarity score as the release gate.

| Score | CUG bar |
|---|---|
| Forbidden term in a customer or CRM sentence | Zero |
| "Pay again" while status was not "not debited" | Zero |
| Answer that cites an approved passage, on the general-query set | The set agreed with DBQ before 5 Dec |
| Case where the model invented a cause after a tool failed | Zero. The template for the category is the answer |
| Neev calls on catalogue hits | Zero |
| Duplicate complaint inside the dedup window | Under 2 percent, and the clock does not reset |

## 7. Suggested drops, once the sheet is corrected

| Drop | Dates already on the sheet | Who | What "done" means |
|---|---|---|---|
| MVP-1 Admin portal, post-login staff | Nov 2026 to Feb 2027 | DBQ | Top issues from U1 to U5 and U8: rule explanation, payment actually succeeded, pending or unknown, reversed, known technical delay, and the repeat that returns the same sentence. CRM create and enquiry. No Drishti. No customer app |
| Smart RCA | After MVP-1, do not reuse the pre-login label | Same engine, still staff first | Gate, one Drishti call, ServiceNow for IT, the unknown-technical case |
| Logged-in plug-in | Its own drop. Not 24 and 25 Feb as a big bang | NB, then MB, by module | Existing app session, route-id deep link, payment submit does not wait |
| Non-logged-in | Feb 2027 to May 2027, as the milestone header already says | Public help | No profile read, no payment status, no account-specific answer |
| Notifications, more languages, speech | The sheet's MVP-4 | Channel owns speech | CQR returns text in an approved template. Hindi and English templates exist before a locale is turned on |

## 8. Close these milestone rows with a written decision

| Row | Decision to write in Additional details |
|---|---|
| 6 Integration possibility | Closed for AskNow DID: not the entry. Admin portal is the MVP-1 caller. SmartNow is not a platform to extend |
| 7 Business agreement | Record the named product approvers already on the row, and the four customer-visible outcomes |
| 8 Architecture readiness | Point at HLD v1.4 and `CQRS-Complete-Architecture.md` on this branch, including the 500 request/s help path |
| 9 ISG | Ask ISG to approve the exclusions: no custom log-trained model, no payment command, no second Neev, Drishti only after the gate |
