# CQR service guide

**Who this is for.** Product and management can read the plain-language section of each service and the use-case table. Developers can read the technical section. Both describe the same eighteen workloads.

| Field | Value |
|---|---|
| Source of truth for behaviour | `CQRS-HLD.md` v1.3, decisions DD-01 to DD-21 |
| Source of truth for build | `CQRS-LLD.md` v1.3, section 2 |
| Diagram | `CQRS-MCP-Microservice-Architecture.md`, section 3 |
| Language | Go for every service below. TypeScript only for the mobile and net-banking SDK. |

Release 1 is CRM staff. Release 2 adds the customer app, the custom UI, and AI Banking. The services are the same. The audience of the sentence changes from staff to customer.

---

## 1. What a person sees

A staff member in CRM, or later a customer in the app, asks why something failed. They receive one of four outcomes.

| Outcome | Example the person sees | Ticket |
|---|---|---|
| Functional guidance | "Your balance is insufficient for this transaction. Please try after adding funds." | No |
| Known technical guidance | "The partner bank is taking longer than expected. You may retry after a few minutes." | Usually no |
| Do not pay again | "We are still confirming this payment. Please do not pay again." | No, unless they raise a complaint |
| We are checking, here is a reference | "We're fixing an issue on our systems." plus a CRM reference | Yes |

They never see a pod name, a stack trace, a service name, or a raw log line. The sentence stored on the case does not change later, even if a better template is published afterwards.

---

## 2. Use cases, and which services run

"Runs" means the service does work for that case. A blank cell means it is not called.

| Use case | What the person asked | api | orch | agent | mcp | intent | context | knowledge | health | decision | evidence | guidance | model gw | tickets | later |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| U1 Balance, limit, KYC, cooling, invalid UPI, memo | "Why did this fail?" and the error code is a business rule | yes | yes | yes | yes | yes | yes if a payment | yes | yes | yes | | yes | only if free text is unclear | | learning records the outcome |
| U2 App showed an error, payment actually succeeded | "Money left my account but the app failed" | yes | yes | yes | yes | yes | yes | | | yes | | yes | | | |
| U3 Payment pending, unknown, or status system down | "Did it go through?" | yes | yes | yes | yes | yes | yes | | | yes | | yes | | | |
| U4 Payment reversed | "I was debited and then credited back" | yes | yes | yes | yes | yes | yes | | | yes | | yes | | | |
| U5 Not debited, known technical delay | "UPI failed, can I try again?" | yes | yes | yes | yes | yes | yes | yes | yes | yes | | yes | | | |
| U6 Unknown technical, logs needed | "Something went wrong", no known pattern | yes | yes | yes | yes | yes | yes | yes | yes | yes | yes | yes | maybe | if severity is high | |
| U7 Whole channel is down | Many customers, same minute | yes | yes | yes | yes | yes | | | yes | yes | | yes | | one parent incident, not one ticket per person | banner from admin |
| U8 Same question asked again | Retry of the same CRM click or the same failure | yes | yes | | | | | | | | | | | | frozen sentence returned, no new work |
| U9 Raise a complaint | "I want a person to look at this" | yes | yes | yes | yes | yes | yes | | | yes | | yes | | yes | grievance clock starts once |
| U10 Open an FD, home loan, or card origination | Not a failed servicing journey | yes | yes | yes | yes | yes | | | | yes | | yes | | | returns out of scope so AI Banking can route it |
| U11 Staff not sure the answer is safe | Low confidence or high impact | yes | yes | yes | yes | yes | yes | yes | yes | yes | maybe | yes | | queued for a human before create | |
| U12 Drishti cannot produce a safe summary | Gate opened, sanitiser rejected the text | yes | yes | yes | yes | yes | yes | yes | yes | yes | yes | yes | | if policy says so | generic sentence, no raw text |
| U13 Model budget used up | Free-text question on a busy day | yes | yes | yes | yes | yes | yes | yes | yes | yes | | yes | called, then shed | | approved template, no invented cause |
| U14 Kill switch | Major incident, product turns CQR off | yes | | | | | | | | | | | | | standard error and a complaint link |
| U15 Contact centre opens yesterday's case | "What were we told?" | yes | yes | | | | | | | | | | | | read of the frozen sentence only |
| U16 New runbook or new known error | Operations publishes a pattern | | | | | | | | | | | | embed | | indexer, then knowledge can find it |
| U17 Customer says the answer was wrong | Thumbs down, or a ticket outcome | | | | | | | | | | | | | | learning, then a human approves promotion |
| U18 Release 2 push or SMS | Ticket status changed after the session | | | | | | | | | | | | | | notify |

"Later" is learning, projections, the indexer, admin, or notify. They do not delay the sentence.

Modules in scope: UPI, IMPS, NEFT, RTGS, cards, bill pay and recharge, login, fund transfer, standing instructions, a general query, and a complaint. Non-logged-in troubleshooting is future scope. CQR does not move money.

---

## 3. The eighteen workloads

### 3.1 `cqrs-api`

**For product and management.** This is the front door. In release 1, CRM is the only caller. In release 2, the mobile app, net banking, and the custom UI use the same door. It checks that the caller is allowed in, that the request is complete, and that it says whether this is Mobile Banking or Net Banking. It does not decide the answer.

**Use cases.** Every row in the table above that starts with a person or CRM. It also stops abuse: too many calls from one customer, a missing correlation id, a token that has expired, and the kill switch (U14).

**What it will not do.** It does not score device risk. The bank edge already does that. It does not look at logs. It does not call the model.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. Was called `cqrs-gateway` in older sections of the HLD. |
| Listens | HTTPS. Query plane `POST /v1/cqrs/q/resolve` and the read APIs. Command plane `/v1/cqrs/c/**` for tickets and feedback. |
| Required headers | `X-Correlation-Id`, `X-FPN` (`MBR` or `NB`), `X-Audience` (`STAFF` or `CUSTOMER`), `Authorization` |
| Calls | `cqrs-orchestrator` over gRPC |
| State | None. Rate-limit counters in Redis. |
| Failure | Auth down: 503, never let the call through. Redis down: a conservative local limit. Kill switch: `CQRS-5030` and the complaint link. |
| Customer id | Taken from the CRM token or the channel token. A customer id typed in the message is ignored. |

### 3.2 `cqrs-orchestrator`

**For product and management.** This is the case manager. It opens the case, remembers the sentence that was shown, and stops the work if time runs out. If the same failure is submitted again, it returns the original sentence and does not investigate twice. In release 2 it is also the door AI Banking knocks on.

**Use cases.** U8 is its special case: the duplicate. It also owns U15, the later read of what was said. Every live case passes through it, including U10 when the answer is "this is not a CQR question".

**What it will not do.** It does not write the sentence itself. It does not call Neev, Drishti, or CRM.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. Contains the old intake package: persist, dedup, F7 short-circuit. |
| Listens | gRPC from `cqrs-api`. In release 2, A2A from the AI Banking orchestrator only. One skill: resolve a CQR issue. |
| Calls | `cqrs-agent` over gRPC. Writes the case row in Cloud SQL. |
| State | The case: status, FPN, audience, correlation id, frozen sentence, template version, grievance clock. |
| Deadline | Functional path within 1.5 s. Known technical within 2.5 s. With RCA within 6 s. After that, return what is already safe, or a case id the caller can poll. |
| Failure | If the agent dies, return the last committed safe sentence or hold the case. Do not invent a cause. |
| Idempotency | Same correlation id and error code inside the window returns the frozen row. A2A task id is the key for AI Banking retries. |

### 3.3 `cqrs-agent`

**For product and management.** This is the only "agent". It decides which questions to ask next, in at most three rounds. It cannot see the database, the logs, or the model directly. It can only ask the tool desk (`cqrs-mcp`).

**Use cases.** All live investigations, U1 to U13 and U9 to U11. It stops early when the payment status already answers the question (U2, U3, U4), so it does not spend time on logs.

**What it will not do.** It does not call FD, RD, deposits, fund transfer, statement, home loan, or card agents. It does not create the CRM ticket itself. It does not change a sentence that was already shown.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. The loop half of the old `cqrs-resolution`. |
| Listens | gRPC from the orchestrator only |
| Calls | `cqrs-mcp` over MCP Streamable HTTP, mTLS. Nothing else. |
| Cap | 3 iterations. Tools inside one iteration may run in parallel and still count as one iteration. One `get_safe_rca`. One Neev chat for the whole case. |
| State | None of its own. The episode is the orchestrator's row. |
| Credentials | No Cloud SQL role. No Drishti role. No Neev secret. No CRM credential. |
| Failure | Orchestrator falls back to the category template and marks the case degraded. |

### 3.4 `cqrs-mcp`

**For product and management.** This is the tool desk agreed in the 28 October meeting. The agent asks for a named tool. The desk checks the request is allowed, then calls the team that owns that tool. There is one desk, not one desk per tool. Mobile Banking logs and Net Banking logs are the same tool. The channel tag picks which logs.

**Use cases.** Every tool call in U1 to U13. It is what stops U6 from reading the wrong channel's logs, and what stops a second model call in U13.

**What it will not do.** It does not contain business rules. It does not store embeddings. It does not hold the Neev password.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. One MCP server. |
| Listens | MCP Streamable HTTP inside the mesh. The agent identity is the only client. Stdio is not used. |
| Calls | gRPC to the tool owner named below |
| Tools | `classify_issue`, `get_context`, `search_known_pattern`, `get_service_health`, `decide`, `get_safe_rca`, `render_guidance`, `propose_ticket`, `neev.chat` |
| Guards | Drops `get_safe_rca` unless decision returned `run=true`. Forces FPN to the value on the case. Rejects a second `neev.chat`. Rejects `k` above 5 on pattern search. |
| Audit | Case id, tool name, latency, allow or deny, token count. No prompt text. |
| Failure | The agent finishes from the tools that succeeded. A failed tool is not retried into a guessed answer. |

### 3.5 `cqrs-intent`

**For product and management.** This answers "what kind of problem is this?" It tries the cheapest method first: the error-code catalogue, then business rules, then a known fingerprint, then a small local classifier. Only if those are unsure, and the customer typed free text, does it ask the model. The model is reached through the model gateway, not directly.

**Use cases.** U1 classification into functional vs technical. U10 detection that the question is actually "open an FD" or "home loan" and must leave CQR. U13 when free text such as "something went wrong" needs a model and the budget is still open.

**What it will not do.** It does not decide whether to retry a payment. It does not read logs. It does not phrase the customer sentence.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment |
| MCP tool | `classify_issue` |
| Order | Catalogue, rules snapshot, fingerprint, in-process classifier, exact cache, then `cqrs-model-gateway` Tier S. Confidence still below 0.6 becomes `UNKNOWN`. |
| Output | Issue type, module, known or unknown, fingerprint, confidence, candidate template, source (`CATALOG`, `RULES`, `LOCAL`, `NEEV`) |
| State | Catalogue in memory. Exact-match cache in Redis. |
| Caps | 256 input tokens, 32 output tokens, temperature 0, one repair then the template |
| Never sent | Raw logs, account numbers, unmasked PAN or card, text over the length cap |

### 3.6 `cqrs-context`

**For product and management.** This checks the facts of this customer's transaction before anyone gives advice. The important fact on a payment is whether the money moved. The app's error screen is not proof. If the status system says the payment is pending or the status system itself is down, the customer is told not to pay again.

**Use cases.** U2 success. U3 pending, unknown, or status down. U4 reversed. U5 and U6 only after status says the debit did not happen. It also rejects a transaction id that belongs to someone else.

**What it will not do.** It does not post a payment, reverse a payment, or read core banking by writing SQL. It uses the existing read-only status API.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment |
| MCP tool | `get_context` |
| Calls | Existing status and profile APIs, mTLS. Timeout 250 ms. No retry. |
| Rule | `shouldRetry` may be true only when status is `NOT_DEBITED`. `SUCCEEDED`, `REVERSED`, `PENDING`, `UNKNOWN`, and a status-API failure force `shouldRetry=false`. |
| Ownership | Customer reference from the token plus transaction id. A mismatch is a tool error, which the API returns as 403. |
| Modules | UPI, IMPS, NEFT, RTGS, fund transfer, cards, bill pay. Non-payment modules skip the money rule. |

### 3.7 `cqrs-knowledge`

**For product and management.** This is the memory of problems we have already explained. It finds a similar known error or a sanitised runbook and returns the template id. It does not store raw logs or engineer notes.

**Use cases.** U1 and U5 when the error code or the text matches a known pattern, so no log search is required. U6 when a near-match exists but decision still wants logs. U16 after the indexer has published a new pattern.

**What it will not do.** It does not answer "what happened to this payment". Status does that. It does not search unsanitised runbooks.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment |
| MCP tool | `search_known_pattern` |
| Store | pgvector on the same Cloud SQL instance. HNSW index. Top matches, maximum 5. |
| Content | Safe reasons, functional patterns, sanitised runbook chunks, fingerprint category. No stack traces. |
| Budget | About 80 ms. An empty result is acceptable. The case continues. |

### 3.8 `cqrs-health`

**For product and management.** This says whether the relevant channel or partner bank is healthy right now, using a snapshot that is refreshed every 15 seconds. It does not call Finacle on every customer question. When the whole channel is down, this is what lets us show one incident banner instead of investigating each person.

**Use cases.** U5, U6, and especially U7.

**What it will not do.** It does not return pod names, namespaces, or restart counts. The snapshot is a sanitised flag: healthy, degraded, or down.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. One leader refreshes Redis every 15 seconds from the projected health feed. |
| MCP tool | `get_service_health` |
| Reads | Redis keys filled by `cqrs-projections`: `service_health_summary`, `partner_bank_status` |
| Budget | About 20 ms. Redis down: the decision treats health as unknown and does not invent an outage. |

### 3.9 `cqrs-decision`

**For product and management.** This is the rules engine. It is deterministic: the same inputs always produce the same outcome. It chooses guidance, a ticket, an escalation, no action, or out of scope. It also decides whether a log lookup is allowed. A model is not allowed to make this choice.

Inside it, two older design boxes still exist as code, not as separate systems: the business-rules adapter, and the RCA gate (conditions C1 to C7, suppressors F1 to F7).

**Use cases.** Every investigated case. U1 stops before logs because the error is functional (F1). U5 stops because the pattern is known (F2). U6 runs logs only when the gate says so. U2, U3, and U4 force "do not retry" even if a template says retry. U10 returns out of scope. U9 and U11 mark a ticket as required or as needing a human check.

**What it will not do.** It does not call Neev. It does not call Drishti. It does not render the sentence.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. Libraries for the old `cqrs-rules` and `cqrs-rca-gate`. |
| MCP tool | `decide` |
| Calls | Existing MB and NB rules service. Local snapshot if that service is down. Reads the rule version from Postgres for audit. |
| Gate runs RCA when any of these is true | C1 technical and unknown. C2 no fingerprint. C3 same error more than 5 times in 2 minutes. C4 partner bank unstable. C5 our channel unstable. C6 correlation anomaly. C7 the customer explicitly asked for support. |
| Gate suppresses RCA when | F1 functional. F2 known fingerprint. F3 a single isolated technical failure. F4 partner bank stable. F5 our services stable. F6 no anomaly. F7 a cached RCA already exists. |
| Output | `GUIDANCE`, `TICKET`, `ESCALATE`, `NO_ACTION`, or `OUT_OF_SCOPE`. Plus `rca.run`, the reason codes, and `should_retry`. |
| Ticket policy | Functional: no ticket. Unknown or high severity technical: CRM and ServiceNow. System-wide outage: one ServiceNow critical incident and a banner, customer tickets folded into it. |

### 3.10 `cqrs-evidence`

**For product and management.** This is the only door to logs. It asks Drishti for a safe summary of this one journey. Mobile Banking and Net Banking use the same door. The FPN on the case selects the channel. The person never sees the log. If Drishti cannot make the summary safe, this service returns "could not sanitise" and the customer gets the generic sentence.

**Use cases.** U6, and U12 when sanitising fails. It does not run for U1 to U5.

**What it will not do.** It does not query BigQuery. It does not store logs. It does not accept a time window above 15 minutes or a call with no correlation id.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. The old safe-RCA client. |
| MCP tool | `get_safe_rca` |
| Calls | Drishti Safe API, mTLS. `POST /api/drishti/safe-rules/resolve` and `GET /cqr/safe-rca`. |
| Timeout | 2.5 s synchronous. After that the case returns 202 and the result is completed in the background. |
| Fail closed | Schema failure or a forbidden term comes back as `SANITIZE_FAILED`. The object is dropped. |
| Cache | By fingerprint and by correlation id, which is how F7 avoids a second lookup. |
| Credential | The only CQR identity allowed to call Drishti. |

### 3.11 `cqrs-guidance`

**For product and management.** This turns the decision into the sentence a person can read. It uses an approved template. A model may rephrase that template only when product has switched the paraphrase flag on, and only from the approved words. The sentence is then frozen on the case. Staff in release 1 and customers in release 2 do not share the same template set.

**Use cases.** Every case that returns text: U1 to U13, including the generic sentence in U12 and the budget fallback in U13. U9 includes the complaint wording and starts the grievance clock by the act of showing "raise a complaint".

**What it will not do.** It does not choose the cause. It does not choose retry on a payment. It does not rewrite a sentence that was already stored.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. Was `cqrs-explain`. |
| MCP tool | `render_guidance` |
| Inputs | Decision, template id, audience, locale |
| Checks | Forbidden-term list from HLD Appendix B. Customer audience rejected if the template is not approved for customers. Locale falls back to `en-IN` when a translation is missing. |
| Paraphrase | Off by default. When on: gRPC to the model gateway, Tier G, about 200 dynamic tokens and 120 output tokens, one try. Timeout or a failed check keeps the template. |
| Store | Templates in Postgres. The frozen sentence is inserted by the orchestrator in the same transaction as the case result. |
| Budget | 50 ms for a template. 1.2 s when paraphrase is on. |

### 3.12 `cqrs-model-gateway`

**For product and management.** This is the only component allowed to talk to Neev, the bank's model platform. It exists so cost, privacy, and the approved model list sit in one place. If the day's model budget is spent, it stops calling Neev and the rest of the system uses the approved template. Customers still get an answer.

**Use cases.** U13, and the rare free-text miss inside U1 and U6. U16 for embeddings, which are not on the customer request. Load tests and shadow traffic use a stub and cannot spend production tokens.

**What it will not do.** It does not decide the case. It does not host a model. It does not log the prompt or the completion.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. DD-11. The only Neev secret in the cluster. |
| MCP tools | `neev.chat` for classify and paraphrase. `neev.embed` is not on the MCP request path. The indexer calls the gateway over gRPC. |
| Callers | `cqrs-intent`, `cqrs-guidance`, `cqrs-indexer`. Not the agent. Not MCP as a holder of the secret. MCP only routes `neev.chat` to this service. |
| Endpoint | Neev governance HTTPS, private, in region. Not a public model URL. |
| Shed | Per request, per customer, per channel, and a global daily budget. At 100 percent return `BUDGET_EXHAUSTED`. Alert at 50 and 80 percent. |
| Stored | Model id, prompt version, operation, token counts, cache hit, latency, correlation id. Not the text. |

### 3.13 `cqrs-tickets`

**For product and management.** This raises the CRM case and the ServiceNow incident when the decision says one is needed. The person gets a reference quickly. The actual create happens just after, so a slow CRM does not hold the answer. The same failure does not open two tickets. Some tickets wait for a person to confirm before they are created.

**Use cases.** U6 and U11 when severity or confidence requires it. U7 as one parent incident. U9 when the customer or the staff member asks for a complaint. U4 and U2 do not ticket unless someone asks for a complaint.

**What it will not do.** It does not put stack traces or raw logs in the CRM case. It does not ticket a functional error such as insufficient balance. It does not reset the grievance clock when a duplicate arrives.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment plus a Pub/Sub consumer in the same deployment. Was `cqrs-ticket`. |
| MCP tool | `propose_ticket`. Returns `proposed`, `deduped`, or `queued_for_hitl` within about 200 ms. |
| Writes | Transactional outbox in Postgres, same transaction as the frozen sentence. |
| Then | HTTPS to CRM and ServiceNow, OAuth client credentials, idempotency key, maximum 5 retries, then a dead letter. |
| HITL | Below the confidence threshold or above the impact threshold: verification queue in admin. SLA auto-escalation if nobody verifies. |
| Dedup | By correlation id, and by fingerprint inside a time window. System-wide incidents suppress per-customer tickets. |
| Payload | Category, safe summary, correlation id, error code, safe root-cause category, runbook id. Nothing internal. |

### 3.14 `cqrs-learning`

**For product and management.** After the case is over, this reads what happened: the customer said the answer helped or did not, and the ticket eventually closed. It updates the statistics. It does not silently turn an unknown error into a known one. A person approves that promotion. Until then, the next customer still gets the careful unknown-error treatment.

**Use cases.** U17. Also the quiet recording after U1 to U13, which does not change the sentence already shown.

**What it will not do.** It does not run during the CRM wait. It does not call Neev on the request. It does not rewrite history.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. Pub/Sub consumer. Minimum 2 replicas. |
| Topics | `cqrs.resolution.completed`, `cqrs.feedback.received`, ticket outcomes |
| Writes | Fingerprint statistics and a promotion proposal in Postgres. Embeddings are refreshed by the indexer after approval. |
| Also | Anonymised customer-impact counts for Drishti. Evaluation sets for the monthly review. No prompt text. |

### 3.15 `cqrs-projections`

**For product and management.** The request path is fast because it does not scan the log warehouse. This job, on a schedule, copies small summary tables into Postgres and refreshes the health snapshot in Redis. Those summaries are what "have we seen this error a lot in the last two minutes?" is answered from.

**Use cases.** It prepares the data for U6 (frequency and anomalies) and U7 (health and partner-bank status). It is not called by a person.

**What it will not do.** It does not read raw log tables. It does not run inside the 1.5 second answer.

**For developers.**

| Item | Detail |
|---|---|
| Process | Scheduled worker. Was `cqrs-projection-workers`. |
| The only BigQuery identity | Summary dataset, partition prune, `maximum_bytes_billed` on every job. |
| Writes | `error_summary`, `fingerprint_summary`, `module_failure_rollup`, `partner_bank_status`, `service_health_summary`, `correlation_lookup`, sanitised health flags. |
| Cadence | About every 15 minutes, plus event-driven updates from Pub/Sub. |
| Heartbeat | A stalled job alerts. The request path then uses the last snapshot and does not fall through to a raw scan. |

### 3.16 `cqrs-indexer`

**For product and management.** When operations add or change a known error or a runbook, this job turns the new text into a searchable vector. Unchanged text is skipped, so we do not pay the embedding model again. Customers are not waiting on this job.

**Use cases.** U16.

**What it will not do.** It does not embed the customer's question on the live request. It does not hold a Neev password. It calls the model gateway.

**For developers.**

| Item | Detail |
|---|---|
| Process | CronJob. Zero replicas when idle. |
| Calls | gRPC `neev.embed` on `cqrs-model-gateway`. Batch. Content hash skip. |
| Writes | pgvector rows in Cloud SQL, sanitised chunks only. |
| Trigger | Schedule, and on demand when admin publishes a runbook change. |

### 3.17 `cqrs-admin`

**For product and management.** This is the control panel for the operating team. It is where approved sentences, error codes, the forbidden-word list, the kill switch, the incident banner, and the queue of tickets waiting for a human live. It is not on the customer path. Turning the kill switch off does not remove the person's ability to raise a complaint.

**Use cases.** U7 banner. U11 HITL queue. U14 kill switch. U16 publishing a pattern that the indexer will embed. Catalogue and template approval with product and compliance.

**What it will not do.** It is not reachable by the AI Banking orchestrator or by the mobile app. It does not serve `POST /resolve`.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. Internal HTTPS. Staff SSO. Minimum 2 replicas. |
| Writes | Postgres for catalogue, templates, flags. Redis for the kill switch and banner so the API sees them quickly. |
| Roles | Template publish requires the approver role. |
| If it is down | The last published config remains in force. |

### 3.18 `cqrs-notify`

**For product and management.** Release 2 only. After a ticket moves forward, this sends a push notification or, if compliance has switched it on, an SMS. It is not deployed for the CRM release, because the staff member is already in the CRM session. Many updates for the same incident collapse into one message so we do not spam the customer.

**Use cases.** U18.

**What it will not do.** It does not decide the case. It does not send a message during the original answer. SMS stays off until compliance enables it.

**For developers.**

| Item | Detail |
|---|---|
| Process | Go Deployment. Not installed in release 1. |
| Listens | Pub/Sub ticket-status events |
| Calls | The bank notification API. No direct telecom integration. |
| Collapse | One notification per incident per customer, not one per retry. |

---

## 4. The client, which is not a service

**CQR Assistant SDK.** TypeScript inside the Mobile Banking and Net Banking apps. Release 2. It shows Ask CQR, sends a failure automatically when the app already has a correlation id, and renders the sentence as text. If CQR cannot be reached, the app shows its normal error and a complaint link. On a payment, if the phone is offline after submit, the local text is "please do not pay again". The SDK does not invent a correlation id.

---

## 5. Platforms we call and do not build

| Platform | Who inside CQR calls it | Product meaning |
|---|---|---|
| Neev | `cqrs-model-gateway` only | The bank's models. We rent a call. We do not train or host one. |
| Drishti Safe API | `cqrs-evidence` only | Log investigation stays inside Drishti. We receive a safe summary. |
| CRM | `cqrs-tickets`, and CRM calls `cqrs-api` in release 1 | The staff desktop is the first user of CQR. |
| ServiceNow | `cqrs-tickets` | The engineering incident. Linked to the CRM case. Safe text only. |
| Status and rules APIs | `cqrs-context` and `cqrs-decision` | Existing mobile and net-banking services. We do not copy them. |
| Finacle, UPI, card switches | Nobody directly | Health is a Redis snapshot. Money status is the status API. |
| BigQuery | `cqrs-projections` only | Summary tables on a schedule. Never on the click. |
| AI Banking orchestrator | Calls us in release 2 | We do not rebuild it, and we do not call the other product agents. |
| Bank notification API | `cqrs-notify` in release 2 | Push and SMS. |

---

## 6. A worked example for a management walkthrough

A CRM user pastes a failed UPI. The error code is "insufficient balance". The FPN says Mobile Banking.

1. `cqrs-api` accepts the staff token and opens the query.
2. `cqrs-orchestrator` creates the case.
3. `cqrs-agent` asks MCP for classification, payment status, a known pattern, and health, together.
4. `cqrs-intent` matches the catalogue. No model call.
5. `cqrs-context` confirms the debit did not happen, and that this UPI belongs to this customer.
6. `cqrs-decision` says functional guidance, no ticket, no logs.
7. `cqrs-guidance` returns "Your balance is insufficient for this transaction. Please try after adding funds."
8. The orchestrator stores that sentence. CRM shows it.
9. A second click returns the same sentence. Drishti is never called. Neev is never called.

If the status API had said pending, step 6 would force "please do not pay again" and step 5's retry flag would be false, even if the error text looked like a timeout.

---

## 7. Where the older names went

| Older name in the HLD or LLD | What to say now |
|---|---|
| `cqrs-gateway` | `cqrs-api` |
| `cqrs-intake` | Part of `cqrs-orchestrator` |
| `cqrs-resolution` | Split into `cqrs-orchestrator` and `cqrs-agent` |
| `cqrs-rca-gate` | Code inside `cqrs-decision` |
| `cqrs-rules` | Code inside `cqrs-decision` |
| `cqrs-explain` | `cqrs-guidance` |
| `cqrs-ticket` | `cqrs-tickets` |
| `model-gateway` | `cqrs-model-gateway` |
| `cqrs-projection-workers` | `cqrs-projections` |
| Safe RCA client | `cqrs-evidence` |
