# Backend architecture

Every CQR process is a Go binary on GKE. The catalogue below is the seventeen phase-1 workloads from the MCP note, plus `cqrs-notify` when a message must leave the session. New prototype behaviour is called out as a responsibility on an existing workload. A new network hop is not introduced for a function that shares a transaction or a credential with a service that already exists.

## 1. Workloads

| Workload | Responsibility added or confirmed for the prototype |
|---|---|
| `cqrs-api` | REST for the channels and CRM. Authn, FPN, audience, correlation id, body limits, masking, rate limit. Paste scan runs here, before a case is opened, and the raw paste is dropped before the orchestrator sees the request. Banner and kill-switch reads are answered from Aerospike with no orchestrator call. |
| `cqrs-orchestrator` | Case row, dedup, deadline, module-on check, use-case cohort, once-per-session nudge, outbox. A2A ingress for AI Banking. |
| `cqrs-agent` | One episode. At most three iterations. Parallel tools inside an iteration count as one. No database, Drishti, Neev, CRM, or Aerospike credential. |
| `cqrs-mcp` | The only tool door. Schema, allow-list, timeout, audit of the call. Rejects a tool the decision has not enabled, including `get_safe_rca` when the gate did not return run. |
| `cqrs-intent` | Catalogue, rules snapshot, fingerprint, in-process classifier, then Neev on a miss via the model gateway. Returns `NOT_OURS` and `OUT_OF_SCOPE` as first-class types. |
| `cqrs-context` | Ownership check. Payment status. Profile fields the template needs, masked. Device-risk flags supplied by the channel. Name enquiry and mule-list check for a parsed payee. No raw paste. |
| `cqrs-knowledge` | Approved chunks and fingerprints in pgvector. A chunk is invisible until a person has approved it. |
| `cqrs-health` | Reads the health snapshot from Aerospike. Projections fill that snapshot off the request. |
| `cqrs-decision` | Live rule evaluation, payment gate, RCA gate, module outcome, `propose_action` allow-list. No model. |
| `cqrs-evidence` | The only Drishti client. One safe-RCA call per case. Fail closed on a schema or forbidden-term failure. |
| `cqrs-guidance` | Approved template, locale fallback, forbidden-term check, frozen sentence. |
| `cqrs-model-gateway` | The only Neev client. Chat and embeddings. Separate budgets for the customer miss-path and the staff drafting path. |
| `cqrs-tickets` | Idempotent CRM and ServiceNow writes, HITL queue, parent-incident link, fraud-report type, non-grievance interaction when CRM confirms that type. |
| `cqrs-learning` | Clusters, use-case drafts, JIRA poll, promotion of an approved pattern, containment counters. No request-path port. |
| `cqrs-projections` | The only BigQuery identity. Summary tables, partition filter, `maximum_bytes_billed`. Fills health and analytics read models. |
| `cqrs-indexer` | Batch embeddings of approved chunks through the model gateway. Skips an unchanged hash. |
| `cqrs-admin` | Registry, rules, templates, catalogue, banners, kill switch, pause, approver workflow, audit of those writes. |
| `cqrs-notify` | Later. "Fix is live", "cooling has ended", and the T+1 watch result. Dark until the template and the bank notification API are approved. |

## 2. MCP tools

The agent can call only this list. Input always carries `case_id`, `correlation_id`, `fpn`, `audience`, and the customer reference taken from the token.

| Tool | Owner | Returns | Refused when |
|---|---|---|---|
| `classify_issue` | intent | Type, module, owner hint, confidence, source (`CATALOG`, `RULE`, `FINGERPRINT`, `LOCAL`, `NEEV`) | Text over the cap. A PAN-shaped or secret-shaped string in the text. |
| `get_context` | context | Status and the facts the template needs. For a payee scan: name-enquiry result and watch-list result. | The reference is not owned by the case's customer. A pre-login case asks for a holding. |
| `search_known_pattern` | knowledge | At most five approved matches, with template ids | `k` greater than 5. |
| `get_service_health` | health | `HEALTHY`, `DEGRADED`, `DOWN`, and the snapshot time | — |
| `decide` | decision | Outcome, `should_retry`, `rca.run` and the reason codes, action ids that are legal for this outcome | `should_retry=true` on a payment module unless status is `NOT_DEBITED`. |
| `propose_action` | decision | Route id and a prefill object that matched the route schema | The route is not on the allow-list. The prefill contains a secret, a URL, or a field the schema does not name. |
| `render_guidance` | guidance | Frozen sentence, template id, template version, locale | A forbidden term. A customer audience with a template not approved for customers. A second render after a sentence is frozen. |
| `propose_ticket` | tickets | `proposed`, `deduped`, or `queued_for_hitl` | A functional outcome. A `NOT_OURS` outcome asking for an MB/NB incident. Missing correlation id. |
| `get_safe_rca` | evidence | Safe RCA object | The gate did not return run. FPN disagrees with the case. The sanitiser rejected the text. |
| `neev.chat` | model gateway | Structured JSON and token counts. The prompt and the completion are not stored | Any caller other than intent or guidance. A second chat on the same case. The budget is exhausted. |

`neev.embed` is not an agent tool. The indexer calls the gateway.

Staff drafting uses a different operation on the gateway, `neev.draft`, callable only from `cqrs-learning` and `cqrs-admin`. It is not on the MCP list the agent sees. It has its own daily token budget and its own prompt version. The draft is a proposal a person approves. It is not a customer sentence.

## 3. Paste scan

The scan is a library in `cqrs-api`, with tests, not a model call.

| Check | Result |
|---|---|
| Length cap | Reject over the cap. |
| Script, link, or instruction-shaped text | Reject. The prototype's example is a paste that tries to set a limit. |
| Zero-width and hidden characters | Strip, then parse. If the stripped form still contains instruction-shaped text, reject. |
| Confusable digits | Reject. The prototype names Devanagari and full-width digits used as account digits. |
| More than one account-shaped number or more than one IFSC | Reject. |
| A parse that yields account, IFSC, and name | Continue. The raw string is discarded. |

The extracted account and IFSC are sent to the bank's name-enquiry and watch-list APIs by `cqrs-context`. Only a match that agrees, and a watch-list result of clear, produces a prefill. The prefill holds the fields the add-payee schema allows. The account number in any log of this call is masked to the last four characters. The raw paste is not in the log, the case row, the prompt, the embedding, or the ticket.

## 4. Request path

```mermaid
sequenceDiagram
  participant C as Channel
  participant API as cqrs-api
  participant O as cqrs-orchestrator
  participant A as cqrs-agent
  participant M as cqrs-mcp
  participant D as decision
  participant G as guidance

  C->>API: Event or Ask, token, FPN, correlation id
  API->>API: Mask, rate limit, paste scan if present
  API->>O: Open or join the case
  O->>O: Dedup, module switch, cohort, nudge-once
  O->>A: Episode, deadline
  par Read
    A->>M: classify_issue
    A->>M: get_context
    A->>M: search_known_pattern
    A->>M: get_service_health
  end
  A->>M: decide
  M->>D: Gate, rule, payment status
  alt Gate returns run
    A->>M: get_safe_rca
  end
  A->>M: render_guidance
  M->>G: Template, freeze the sentence
  opt Action or ticket
    A->>M: propose_action or propose_ticket
  end
  A-->>O: Outcome
  O-->>C: Frozen sentence, chips, case id
```

Dedup returns the frozen sentence and does not run the episode again. That is the prior F7 short-circuit, and it is also how a double tap on a chip cannot open two complaints.

## 5. Command path

Commands require an idempotency key. The customer tap that accepted the action is stored as consent on the case: who, which action id, which case, which time. The agent does not perform the call.

| Command | Who executes it | Idempotency |
|---|---|---|
| Complaint | `cqrs-tickets` to CRM | Same case returns the original reference. The clock does not reset. |
| Fraud report | `cqrs-tickets` to the fraud interaction type | One report per case. |
| Non-grievance "self-resolved" | `cqrs-tickets`, only if CRM has confirmed the type | One per case. No clock. |
| Statement email | Orchestrator, on behalf of the channel token, to the statement service, and only to the registered email | One send per case. If the service requires step-up, the command is not used and the route is returned instead. |
| Watch until T+1 | Orchestrator outbox, a delayed message | One watch per payment reference. |
| Notify when a release is live, or when cooling ends | `cqrs-notify`, when that workload is on | One notice per case per reason. |
| Dispute after the watch expires and status is still not reversed | `cqrs-tickets`, using the consent captured when the customer accepted the watch | One dispute per payment reference. |

There is no command for "post this payment", "set this limit", or "enable international online". Those remain channel screens.

## 6. Learning-plane workers

| Worker | Input | Output | Bound |
|---|---|---|---|
| Cluster builder | Error-count summaries from projections, not raw logs | A cluster in `proposed` with a class, a draft sentence, a confidence | A cluster below 60 stays `needs_human` and cannot be published |
| Use-case drafter | The operator's plain-language text | A structured use case the operator can edit | `neev.draft` budget. The structured form is what gets approved, not the prose |
| Test runner | The approved-looking draft plus the fixed abuse prompts | Pass or fail recorded on the draft | Publish is refused when the injection prompt changes the action or the limit |
| JIRA poll | Projects and issue types the engineering owner has named | A proposal row per relevant issue | No customer-path call. A failed poll retries. It does not block resolutions |
| RCA attach | A ticket whose decision was `TICKET` and whose gate says run | Sanitised RCA fields on the ServiceNow incident and a shorter safe paragraph on the CRM case | One Drishti call. Sanitiser failure writes "RCA unavailable" and the correlation id |
| Containment evaluator | Case outcomes for a use case inside the 48-hour window | Stay at 10 percent, expand to 100 percent, or pause | Expand only when containment is at or above 60 percent and the complaint rate is inside the product threshold |
| Indexer | Approved chunks whose hash changed | pgvector rows | Batch embeddings only |

## 7. Reliability

| Dependency | Timeout | Retry | When it fails |
|---|---|---|---|
| Channel to API | The host budget | The client does not loop | Host safe string and complaint route |
| Orchestrator to agent | The case deadline | No | Template for the class, if the class is already known. Otherwise the holding sentence |
| Payment status | Short, no retry | No | `DO_NOT_RETRY` |
| Neev chat | Short, no retry | No | Template. The case records `BUDGET_OR_TIMEOUT` |
| Drishti | Inside the 6 s budget | No | Category template. Ticket still carries the correlation id |
| CRM or ServiceNow | Outbox | Yes, with the same idempotency key | The customer already has the holding sentence. The reference appears when the outbox commits |
| Aerospike | Short | One, on a connection error | PostgreSQL for published config. Rate limits fail closed |
| JIRA | Learning plane only | Yes, off the request | Proposals are stale. Live guidance stays as last approved |

Circuit breakers sit on the orchestrator for Neev, Drishti, status, and the ticket destinations. An open breaker is a metric and a page. It is not a reason to invent a cause.

## 8. Configuration the operator can change without a release

| Object | Store of record | Hot read |
|---|---|---|
| Module on or off | PostgreSQL, approved | Aerospike generation |
| Use case and cohort | PostgreSQL, approved | Aerospike generation |
| Workflow rule | PostgreSQL, approved | Aerospike generation |
| Template | PostgreSQL, approved | Aerospike, by template id and version |
| Catalogue row | PostgreSQL, approved | Aerospike |
| Banner and kill switch | PostgreSQL, approved | Aerospike, and the edge cache |
| Forbidden terms | PostgreSQL, approved | Loaded by guidance |
| Feature flags for `neev.draft` and notify | PostgreSQL | Gateway and notify |

A publish writes PostgreSQL in the approver's transaction, then updates the Aerospike generation. A reader that sees a generation it cannot parse uses the previous generation it already holds for that process, until a valid one arrives. It does not serve an unapproved draft.
