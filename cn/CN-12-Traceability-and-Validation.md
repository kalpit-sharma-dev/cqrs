# Traceability and validation

Every element extracted in [CN-01-Prototype-Extract.md](CN-01-Prototype-Extract.md) has a home. A row with no home would be a gap. A home with no row would be scope this prototype did not ask for.

## 1. Capabilities

| # | Home |
|---|---|
| 1 Coverage | Module registry. [CN-03](CN-03-Target-Architecture.md), [CN-09](CN-09-Journeys.md) |
| 2 Ours or not ours | `classify_issue` outcome `NOT_OURS`. Journey 6. Biller cluster |
| 3 Proactive | Allowed event reasons. Nudge-once. Journeys 1, 5, 7 |
| 4 Deep links | Route catalogue in [CN-11](CN-11-Contracts.md) |
| 5 Plug and play | Use-case versions, cohort, pause, module switch |
| 6 JIRA with a person | [CN-10](CN-10-Ops-Auto-RCA.md) section 3 |
| 7 Action | `propose_action` and the command list. CN-D04 |
| 8 Resolve in session | Deterministic ladder before Neev and before RCA. Counters in CN-09 |
| 9 Many sources | One reader per source, section 2 of this file |

## 2. Sources

| Source | Reader | On the customer wait |
|---|---|---|
| FAQs and policy rules | Approved chunks and the workflow-rule row | Yes, the rule and the template |
| JIRA and release notes | Learning-plane poll, then the defect row | The defect row only |
| CRM resolved cases | Approved chunks, and the ticket adapter for a new case | The chunk. The write is the outbox |
| Profile and holdings | `cqrs-context` against the profile API, ownership-checked, masked | Yes, and only the fields the template names |
| Device metadata | Flags on the event, from the edge | Yes |
| Complaint patterns | Fingerprint and pgvector | Yes |
| MB/NB back-end logs | Drishti, via the safe object | Only when the gate returns run |
| In-app behaviour | Fields on the event: screen, attempt count, app-switch signal the host chooses to send | Yes. An app inventory is not this source |

## 3. Journeys and ops tabs

| Prototype | Specification |
|---|---|
| Journey 01 login | [CN-09](CN-09-Journeys.md) |
| Journey 02 transfer | CN-09 |
| Journey 03 statement | CN-09 |
| Journey 04 payee | CN-09 and the paste contract |
| Journey 05 risky | CN-09 |
| Journey 06 not ours | CN-09 |
| Journey 07 card | CN-09 |
| Error intelligence | [CN-10](CN-10-Ops-Auto-RCA.md) section 1 |
| Analytics | CN-10 section 4 |
| Use-case builder | CN-10 section 2 |
| Live registry | CN-10 section 2 |
| JIRA config | CN-10 section 3 |
| Module switch | CN-05 configuration |
| Workflow rule | CN-06 and journey 2 |
| Audit log | `admin_audit` |
| Capability map | CN-01 and section 1 of this file |
| Reasoning panel | Staff trace. CN-D11 |

## 4. Phone screens

| Screen in the script | Owner |
|---|---|
| Login, MPIN, reset, OTP | Host app. CQR never collects the secret |
| Home | Host. The module does not redraw the home |
| Transfer status, UPI sheet, pay-to-payee | Host, opened by route id |
| Statement | Host, plus the email command when the service allows it |
| Add payee | Host, fields set from the scan handoff |
| Blocked | Host, with the security sheet |
| Cards | Host card controls, opened by route id |
| Assist sheet, nudge, chip, toast | React Native module and the web panel |

## 5. Validation before a module is switched on

| Gate | Pass |
|---|---|
| Security tests in [CN-07](CN-07-Security-PII.md) | All green, including the paste fixtures and the cross-customer test |
| Payment matrix | Success, not debited, reversed, pending, unknown, status down. Only "not debited" may offer another rail |
| Forbidden term in a customer sentence, a CRM paragraph, or a ServiceNow RCA block | Zero |
| Cluster below 60 published | Impossible in the test, and paged in production |
| Money use case with a single approver | Rejected |
| Author approves their own draft | Rejected |
| Kill switch | Complaint route, no case |
| Banner stress | No agent, Neev, Drishti, or status call |
| RCA attach of a simulated month at 7,000 | Each ticket has a safe object or an explicit "unavailable", and a correlation id |
| Dedup | One complaint, one clock, one external ticket |
| Module off | Phone-banking route, no product call |
| Locale | No template key shown. A locale without approved templates cannot be enabled |
| PII scan of logs and of the outbox | No PAN, secret, raw paste, or full account number |
| Containment job | A fixture cohort under 60 percent pauses and does not expand |

## 6. Confirmations that sit outside this repository

| Item | Owner | Why it is not decided here |
|---|---|---|
| The grievance due time | Compliance | The prototype does not set it. The clock starts once, and the number is theirs |
| CRM has a non-grievance interaction type | CRM owner | CN-D10. Until they confirm, self-resolved stays in CQR only |
| Neev does not retain prompts for training | Neev owner | CQR already does not store them. The platform confirmation is still required |
| The complaint-spike multiple | Product | CN-D07. Publish of the first use case waits on this setting |
| Production cooling hours and rupee caps | Product and risk | The HTML seed is a fixture |
| Which JIRA projects the poll may read | Engineering | Capability 6 needs a named scope, not access to every project |
| Device-risk flag names for the remote-access pattern | Channel and fraud | Journey 5 consumes flags. It does not define the detector |
| The help-request rate | Channel telemetry, Phase 0 | CN-D01. Capacity above the small floor waits on this measurement |
| A disaster-recovery drill that records the recovery point and the recovery time | Production engineering | The targets stay 5 minutes and 30 minutes, unproven until the drill |
| Statement service accepts an on-behalf-of email to the registered address | Statements | If it does not, journey 3 is a route, and the command stays off |

## 7. Release order

The order follows the prototype ("logged-in first, then pre-login") and the prior decision that staff use the engine before the customer base does.

| Drop | Who | What "done" means |
|---|---|---|
| 1 | Ops console and CRM staff | Registry, rule, templates, maker-checker, error intelligence, use-case builder, JIRA proposals. No customer app. No Drishti on the happy path |
| 2 | Logged-in Mobile Banking, by use case, at 10 percent | Journeys 1, 2, 4, 6, 7, and journey 3 when the defect row is approved. React Native module behind the host flag |
| 3 | Logged-in Internet Banking | The same use cases, web panel |
| 4 | AI Banking | A2A, `OUT_OF_SCOPE` proven against an origination utterance |
| 5 | Investigation RCA | The attach job, on real tickets, at the 7,000-a-month shape |
| 6 | Pre-login | Journey 5 and login failure only |
| 7 | Notify | Cooling ended, fix is live, watch result |
| Later | Loans, deposits, investments, and any module still off | Only after a use case passes section 5 |

A drop does not switch every module on. Capability 5 is the mechanism that keeps the later modules dark without a second project.

## 8. Industry checks applied to this set

| Practice | Where it is applied |
|---|---|
| One writer per fact, outbox for side effects | CN-05, CN-06 |
| Idempotency on every command | CN-11 |
| Fail closed on safety checks | Paste, sanitiser, rate limit, Aerospike loss, confidence below 60 |
| Least privilege per workload | Separate credentials for Neev, Drishti, and the databases. The agent has none of them |
| Bounded generative use | One chat on a miss, no chat on the RCA, embeddings in batch |
| Maker-checker and a cohort | CN-10 |
| PII minimisation and purpose limitation | CN-07 inventory. No column "for later" |
| Correlation for forensics | Required id, 180-day security audit, raw logs left in Drishti |
| Cost as a constraint | CN-08. Login rate does not create a model call or a log line |
| A documented failure mode for unknown demand | Shed, banner, parent incident |
| Extensibility by data and by adapter | New module is a row. New channel is an adapter. New product agent is `OUT_OF_SCOPE` |

## 9. Files this set does not change

The HLD, the LLD, the MCP note, the service guide, the scale validation, and the other existing markdown remain the record of the decisions they made. Where a figure in those files differs, CN-D01 and CN-D02 say so, and the later file wins for the figure it names. Behaviour that is not named in CN-D01 through CN-D14 is unchanged.
