# Scale, performance, cost, and logging

The numbers in section 1 are arithmetic on the volumes in the brief. They are not traffic measurements. The help-request rate is not in the brief and is not in the prototype. It is not turned into a capacity fact.

## 1. Arithmetic that is determined

| Quantity | Value | Derivation |
|---|---|---|
| Customers | 5,50,00,000 | Given. 5.5 crore. |
| Logins a day | 1,70,00,000 | Given. 1.7 crore. |
| Average login rate | 196.8 logins a second | 1,70,00,000 / 86,400. |
| Investigation tickets a month | 7,000 | Given. |
| Investigation tickets a day, 30-day month | 233.3 | 7,000 / 30. |
| Investigation tickets a second, average | 0.0027 | 7,000 / (30 × 86,400). |
| Tickets per login | 0.00137 percent | 7,000 / (1,70,00,000 × 30). |

What those rows mean for the design:

- The investigation and auto-RCA path is a small queue. A worker that attaches a sanitised RCA can run with low concurrency and still drain 7,000 a month with a large margin. This path is not a reason to scale Drishti, Neev, or PostgreSQL with the login rate.
- The login rate is a reason to keep the resolution chain off the login. If every login called the agent, the system would be sized for an empty conversation 1.7 crore times a day. The prototype does not ask for that. It asks for a response when a failure, a decline, a repeated MPIN, a risky-app block, or an explicit Ask happens.
- The one read that may follow app-open is the banner, and only so an outage sentence is already there. That read is a cache read. It does not open a case.

## 2. What is deliberately not derived

| Not given | Why it is not filled in |
|---|---|
| Help requests a day | The prior design assumed 2 to 5 percent of logins. That assumption is not in the HTML and not in the brief. CN-D01 leaves it unmeasured. |
| Peak-to-average ratio | Not in the sources. The failure mode for an unmeasured peak is defined in section 4, so the design does not need a guessed multiplier to be safe. |
| How many of the 7,000 tickets need a Drishti call | At most 7,000 a month. Functional complaints the customer insisted on do not open the gate. The gate can only reduce this number. |

### Sensitivity, labelled as sensitivity

If a later measurement finds a help rate, the average rate is `logins × rate / 86,400`. The table is a calculator. It is not a forecast and it is not a requirement.

| If the help rate were | Help requests a day | Average requests a second |
|---|---|---|
| 0.1 percent of logins | 17,000 | 0.20 |
| 1 percent | 1,70,000 | 1.97 |
| 5 percent, the old assumption's high end | 8,50,000 | 9.84 |

The prior design's 500 requests a second, with shed at 1,000, sits far above every row of this table. That headroom can stay as a stress ceiling for the resolution chain. It is not evidence that the traffic exists. Phase 0 measures the rate from channel telemetry before anyone treats a row as the forecast. Until then, autoscaling starts from a small floor and the shed is the protection.

## 3. Latency budgets

These match the HLD budgets. They apply to the help path. They are not added to payment submit.

| Path | P95 |
|---|---|
| Banner or kill switch | The edge cache. No agent, no Neev, no status read. |
| Rule or catalogue outcome | 1.5 s |
| Known pattern | 2.5 s |
| Safe RCA the customer is waiting on | 6 s, otherwise the case goes async |
| Ticket reference | 8 s to the holding sentence and the reference when the outbox has accepted it. The external ticket id can follow. |
| RCA text on the ticket | Minutes. It is not part of the customer P95. |
| JIRA poll, embeddings, cluster build | Minutes to hours. Off the request. |

Status reads are not retried. Neev calls are not retried. A retry storm against the payment-status API during an outage is a worse incident than a slow explanation.

## 4. How the unmeasured peak fails safe

| Pressure | Response |
|---|---|
| Banner read rises with app opens | Served from the edge cache and Aerospike. The resolution deployment does not scale with it. |
| Failure events spike because a module is down | Health snapshot is already `DOWN`. `decide` returns the banner outcome. New incidents collapse to the parent fingerprint. |
| Neev budget is exhausted | Template. The customer still gets the catalogue sentence. |
| Resolution concurrency hits the ceiling | Shed to the template and the complaint route. The API returns a specific code the client already knows. |
| Ticket destination is slow | The outbox holds the work. The customer has the holding sentence. |
| Someone wires the module to login success | The API rejects a call whose reason is not in the allowed event list. This is a contract check, not a convention. |

The allowed event reasons are `LOGIN_FAILURE`, `JOURNEY_ERROR`, `DECLINE`, `DEVICE_BLOCK`, `ASK`, and `CRM`. Anything else is a client defect and is refused.

## 5. Cost

Prices move and belong on the Neev price card and the GCP billing export. The monthly list-price bill for the whole running system, pod by pod, is [CN-15-Run-Cost.md](CN-15-Run-Cost.md). The controls below are the architecture.

| Cost driver | Control | Why it stays small at these volumes |
|---|---|---|
| Neev chat on the customer path | Called only when catalogue, rule, fingerprint, and the local classifier miss. One call per case. No retry. Daily token ceiling sheds to the template | A login is not a call. A catalogue hit is not a call. |
| Neev draft on the staff path | Separate budget. Human-paced. A draft is not a customer sentence | Operators and cluster reviews are not 1.7 crore a day. |
| Neev embeddings | Batch, approved chunks, skip unchanged hashes | Not on the request. |
| Drishti | Gate, one call, cache by fingerprint. Async for the ticket attachment | Bounded by the investigation volume and by the gate, not by logins. |
| BigQuery | Summary tables, partition filter, `maximum_bytes_billed`, projections identity only | CQR does not scan raw logs. |
| PostgreSQL | Cases exist for help requests and for the 7,000 tickets. Not for logins. Monthly partitions | The unmeasured help rate is the size driver, which is why Phase 0 measures it before the instance is scaled up "to be safe". |
| Aerospike | One cluster, overwrite-in-place snapshots, TTLs, HMAC keys | The data set is live keys, not 5.5 crore session documents. |
| Cloud Logging | The policy in section 6 | An audit row per login, or a `DATA_READ` per SQL read, would cost more than the work. |
| Load tests | Stub Neev and stub Drishti | A load test does not call production models or scan production logs. |

The prior target that Neev serves a small minority of resolutions, and that workload `DATA_READ` stays off, remains the right economic shape. CN-D01 removes the need to defend that shape with a 10-lakh-request assumption. The shape is right at the volumes that are actually given, and it stays right if the sensitivity table's highest row is what Phase 0 later measures.

## 6. Logging policy

### 6.1 What is logged at 100 percent

| Event | Fields | Where |
|---|---|---|
| Security reject: bad token, cross-customer, secret-shaped field, injection-shaped paste | Correlation id, reason code, hashed customer ref. No body | Security log, 180 days |
| Admin publish, reject, pause, kill switch, break-glass | Actor, role, object id, generation, before/after hash | `admin_audit` and the platform admin activity log |
| Tool call | Case id, tool name, latency, result code. Arguments are the case handle, not the paste and not the account | Trace |
| Decision | Case id, outcome, rule generation, template id and version, gate reason codes | `case_trace` |
| Ticket outbox | Idempotency key, destination, result | `ticket_outbox` |
| Dependency failure | Dependency, circuit state, correlation id | Error log |

### 6.2 What is sampled or omitted

| Event | Policy |
|---|---|
| Successful banner read | Metric only. No access log line per read. |
| Successful resolution | Trace sampled. The case row is the record, and it already exists. An application log of the sentence would duplicate it and would grow with the help rate. |
| Health-check and readiness | Metric. |
| Request body | Not logged. |
| Prompt and completion | Not logged. |
| Raw paste, full account, secrets | Not logged. A detector on the log pipeline drops a line that matches a PAN, a PIN-shaped field, or the paste field name, and counts the drop. |

### 6.3 Data Access audit

Workload identities for Cloud SQL, BigQuery, Secret Manager, KMS, and Neev do not enable `DATA_READ`. Admin activity logs stay on. A narrow break-glass sink is the only billed audit of data reads. This is DD-16, restated because the login figure changed and the conclusion did not: an audit row per read at this estate is a cost and a privacy problem, and it does not improve the control that the decision trace already provides.

### 6.4 Correlation

`correlation_id` is required on resolve and on every command. It is the trace id. It is the key Drishti uses when an investigator opens the ticket. A case without one is not created. The channel owns creation of the id at the start of the journey, which is the only way a later RCA can be joined to the logs of that journey.

### 6.5 Metrics that page

| Metric | Why it pages |
|---|---|
| Forbidden term returned, or found in an outbox payload | Customer-safety failure. |
| `should_retry=true` while status was not `NOT_DEBITED` | Second-debit risk. |
| Sanitiser reject rate | Drishti contract drift. |
| Neev budget burn | Cost. |
| Shed rate | Capacity. |
| Outbox age | Ticket destination. |
| Cluster published below 60 | Control bypass. Should be impossible. A non-zero value is a defect. |
| Containment of a 10 percent cohort | Product. A breach pauses the use case. |
| Cross-customer reject | Expected to be non-zero in attack. A sudden rise pages. |

Dashboards for the ops analytics tab read `containment_daily` and the projection counts. They do not query Cloud Logging for customer text.

## 7. Performance tests that match this file

| Test | Pass |
|---|---|
| Banner path at a multiple of 196.8 requests a second, and at the inherited stress ceiling of 1,00,000 requests a second | Zero calls to the agent, Neev, Drishti, or payment status. The 1,00,000 figure is a stress ceiling carried from HLD v1.4. It is not a forecast for 1.7 crore logins. |
| Resolution path | Meets the P95 budgets with Neev and Drishti stubbed, then again with them in a non-production environment for a short run. |
| Investigation path | 7,000 RCA attachments in a simulated month complete, each payload free of forbidden terms, without a raw log in CQR. |
| Shed | Over the concurrency ceiling, the client receives the shed code and the complaint route, and no partial ticket. |
| Idempotency | A duplicated command creates one external ticket. |
