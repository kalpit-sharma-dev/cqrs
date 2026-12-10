# Data architecture

Two stores hold CQR state. PostgreSQL is the system of record: cases, sentences, tickets, registry, knowledge, audit. Aerospike is the hot projection: anything the request path reads on every call and can rebuild from PostgreSQL or from a projection job. pgvector is an extension on the same PostgreSQL. BigQuery is not on the request path. Drishti owns raw logs. CQR does not keep a copy.

The brief names Aerospike. CN-D02 assigns it the role Memorystore had in HLD v1.4, and does not keep both.

## 1. What is stored where

| Data | System of record | Hot projection | Never stored |
|---|---|---|---|
| Case, outcome, frozen sentence, template id and version | PostgreSQL | Case-id pointer and dedup key in Aerospike, with a short TTL | A second copy of the sentence that can drift |
| Ticket reference, idempotency key, grievance clock | PostgreSQL | Idempotency key in the strong-consistency Aerospike set | Stack traces, pod names, raw logs |
| Sanitised RCA attached to a ticket | PostgreSQL, and the fields pushed to ServiceNow and CRM | None | The Drishti internal object |
| Module, use case, rule, template, catalogue | PostgreSQL | Aerospike generation | Unapproved drafts in the hot set |
| Approved knowledge chunks and embeddings | PostgreSQL + pgvector | None. The HNSW index is the read path | Raw logs, raw paste, unapproved text |
| Health snapshot, banner, kill switch | PostgreSQL for the banner text; the health snapshot is a projection | Aerospike | Per-login history |
| Rate limit, nudge-once, cohort bucket | Derived | Aerospike, TTL | — |
| Error-cluster aggregates | PostgreSQL for the proposal; counts from projections | None on the request | Raw error strings that contain an account or a name. The cluster key is the normalised code and module |
| Staff audit | PostgreSQL, append-only, and the bank's admin activity log | None | — |
| Prompt and completion | Not stored | Not stored | The text itself |
| Raw paste | Not stored | Not stored | The text itself |
| MPIN, OTP, UPI PIN, card PIN, CVV, full PAN | Not stored | Not stored | The secret itself |

## 2. PostgreSQL

Cloud SQL for PostgreSQL, private IP, CMEK, regional, with a cross-region replica in asia-south2 for the recovery point already proposed in the HLD. pgvector is enabled for the knowledge tables only.

Logical groups, not a second database per service:

| Schema | Tables | Writer |
|---|---|---|
| `case` | `resolution_case`, `frozen_sentence`, `case_action_consent`, `case_trace` | Orchestrator |
| `ticket` | `ticket_outbox`, `ticket_link`, `rca_attachment`, `watch` | Tickets, learning for the RCA attachment |
| `registry` | `module`, `use_case`, `use_case_version`, `workflow_rule`, `template`, `catalogue_entry`, `forbidden_term`, `banner` | Admin |
| `knowledge` | `chunk`, `chunk_embedding`, `fingerprint`, `defect_link` | Indexer and admin |
| `learn` | `cluster`, `jira_proposal`, `containment_daily` | Learning |
| `audit` | `admin_audit` | Admin |

`resolution_case` carries `case_id`, `correlation_id`, `fpn`, `audience`, `caller` (`MB`, `NB`, `AI_BANKING`, `CRM`), `customer_ref` as the tokenised reference, `module`, `outcome`, `use_case_id`, `use_case_version`, `created_at`. It does not carry a free-text transcript. The typed Ask, when present, is stored masked: digits reduced, emails reduced, and the original dropped after masking. The mask is what CRM can later read, and it is the same mask that was eligible for the model.

`frozen_sentence` is insert-only. An update of a template does not update this row.

`case_trace` stores the staff trail: event type from the prototype's set, source keys that returned, capability ids, and the decision codes. It is retained with the case. It is not returned on the customer API.

`ticket_outbox` is the transactional outbox. The publisher is the only component that calls CRM and ServiceNow.

Partitions: `resolution_case` and `case_trace` by month. `admin_audit` by month. Indexes are the access paths the APIs actually use: `(customer_ref, created_at)`, `(correlation_id)`, `(idempotency_key)`, `(fingerprint, status)`.

## 3. Aerospike

One cluster in asia-south1, replication to the standby region, private network, encryption in transit and at rest with the bank's key. Two namespaces.

| Namespace | Consistency | Sets |
|---|---|---|
| `cqrs_hot` | AP, in-memory with persistence | `banner`, `module_gen`, `rule_gen`, `usecase_gen`, `template`, `catalogue`, `health`, `fingerprint_cache`, `nudge_once`, `rate` |
| `cqrs_ctrl` | Strong consistency, used only for keys that must not double-apply | `idempotency` |

| Set | Key | Value | TTL |
|---|---|---|---|
| `banner` | `global` or module | Sentence id, generation, kill flag | Until replaced |
| `module_gen` | module | On or off, generation | Until replaced |
| `rule_gen` | rule id | The approved JSON the journey reads | Until replaced |
| `usecase_gen` | use case id | Status, cohort percent, generation | Until replaced |
| `template` | template id + version + locale + audience | The approved text | Until replaced |
| `catalogue` | fpn + code | Class, outcome hint, template id | Until replaced |
| `health` | module | Status, snapshot time | Short, overwritten by projections |
| `fingerprint_cache` | fingerprint | Safe outcome pointer, so a known pattern does not re-enter the model | Minutes, configured |
| `nudge_once` | session hash + use case id | Shown | Session length |
| `rate` | hashed customer ref, and a global bucket | Counter | Window |
| `idempotency` | command key | Result pointer | The dedup window the ticket policy sets |

Keys that identify a person are an HMAC of the customer reference, with the key in Secret Manager. The account number is not a key. The raw paste is not a value.

A generation is a monotonic integer written with the publish. Readers pass the generation they observed into logs so a decision can be tied to the rule version that was live.

Aerospike is sized for the banner read at login rate and for the resolution reads, with headroom. It is not sized by storing a session for every customer. 5.5 crore customers do not become 5.5 crore resident records. TTLs and overwrite-in-place snapshots keep the data set to live keys.

If Aerospike is down, published config is read from PostgreSQL, rate limiting fails closed, and the banner path returns the last edge-cached banner or the host's safe string. Idempotency fails closed: a command whose key cannot be reserved is not sent to CRM a second time blindly. It is retried from the outbox, which is in PostgreSQL.

## 4. Embeddings

A chunk is eligible for `neev.embed` only after a person has approved the text. The text is the redacted resolution, the FAQ, or the runbook passage. The embedding row stores the chunk id, the model id, the content hash, and the vector. Re-embedding runs when the hash changes. The customer path does not call the embedding API.

`search_known_pattern` filters by module and by approved status before the nearest-neighbour step, and returns at most five rows.

## 5. Projections and BigQuery

`cqrs-projections` reads summary tables that Drishti or the bank pipeline already publish. It writes:

- the health snapshot in Aerospike
- daily counts by module and class, for the analytics tab
- daily counts by error code, for the cluster builder

Every job has a partition filter and `maximum_bytes_billed`. A job without a partition filter does not ship. CQR has no identity that can select from raw log tables.

## 6. Retention

| Data | Retention | Reason |
|---|---|---|
| Admin audit, security events, the decision trace on a case that was ticketed | 180 days online in India, then the bank's archive | CERT-In direction, as already used on this branch |
| Frozen sentence and ticket link | The grievance and the ombudsman window Compliance sets, which may be longer than 180 days | The sentence is the record of what the customer was told |
| Self-resolved case with no complaint | Shorter, set with the DPO. The trace is enough to reproduce the decision for the learning review | Purpose limitation |
| Masked Ask text | Same as the case | It is part of the record of the question |
| Aerospike TTLs | As in the table above | Hot keys are not a second archive |
| Neev prompts | Not retained by CQR | The Neev owner's confirmation that the platform also does not train on them remains an open item |
| Backups | Encrypted, in India, restore tested | The recovery point proposed in the HLD is 5 minutes and the recovery time is 30 minutes. Both still require a drill |

Erasure under DPDP tokenises the direct identifiers on the case and does not rewrite the frozen sentence inside the retention window. A legal hold blocks erasure. Embeddings of a chunk that contained a direct identifier are deleted with the chunk. The HMAC key is not used to make an erased customer searchable again.

## 7. Consistency

| Read | Guarantee |
|---|---|
| Banner, module, rule, template | Read-your-writes for the approver is not required on the customer path. A publish is visible within the Aerospike replication lag, which is inside a second on a healthy cluster. The PostgreSQL commit is the record. |
| Idempotency | Strong. A duplicate command returns the first result. |
| Frozen sentence | Written in the same transaction as the outcome. A crash after the sentence and before the response still returns that sentence on retry. |
| Ticket | Outbox in the same transaction as the decision to ticket. The external create is at-least-once with the idempotency key. |
| RCA attachment | At-least-once. A second attach overwrites with the same safe object or no-ops if the hash matches. It does not append a second narrative. |

## 8. PII in the data model

The column-level rule is in [CN-07-Security-PII.md](CN-07-Security-PII.md). The structural rule is: if a column is not in the list of allowed case fields, it does not exist. There is no `jsonb` dump of the channel request. Prefill that was accepted is stored as the route id and the non-secret fields the schema names, with the account number masked. Device-risk is stored as flags, not as an app inventory.
