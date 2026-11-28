# Coverage for management

Management asked for four things from the concept-note set: a refined architecture, the system design, the number of components, and the infrastructure cost. All four are in this folder. This note is the page that puts them on one table, and it applies the two rules a banking review will test the design against: it has to be operable when a zone or a region is lost, and it has to spend money on that resilience rather than on idle capacity.

The product, the volumes, and the controls are unchanged. What this note selects is the production floor. CN-D15: three pods per request-path service in Mumbai, one warm pod in Delhi, spot capacity for the learning plane.

## 1. What was asked, and where it is answered

| Asked | Answer | File |
|---|---|---|
| Refined architecture | One resolution engine, four adapters, three planes. A login does not enter the engine. | [CN-03](CN-03-Target-Architecture.md) |
| System design | Channels, the eighteen Go workloads, data stores, security, journeys, tickets, contracts. | [CN-04](CN-04-Frontend.md) through [CN-11](CN-11-Contracts.md) |
| Number of components | Counted in section 3 of this note. | This file, from [CN-05](CN-05-Backend.md) |
| Infra setup and cost | Pods, machines, disk, Pub/Sub, and the lines at zero. | [CN-15](CN-15-Run-Cost.md), with the production selection in section 4 here |
| Banking controls | The regulatory mapping and the release gates. | [CN-07](CN-07-Security-PII.md), [CN-12](CN-12-Traceability-and-Validation.md) |
| Scale, without paying for a guess | The volume arithmetic, the shed, and section 5 here. | [CN-08](CN-08-Scale-Cost-Logging.md) |
| Decisions still with an owner | Ten items. They are listed in section 7. They are not filled in with a guess. | [CN-12](CN-12-Traceability-and-Validation.md) section 6, [CN-13](CN-13-Questions-for-Owners.md) |

Nothing in the prototype is without a home. [CN-12](CN-12-Traceability-and-Validation.md) maps every capability, source, journey, and ops tab.

## 2. The architecture, in one page

```text
Mobile Banking (React Native)  \
Internet Banking (web)          \  bank edge, already there
AI Banking (A2A)                /  --->  one Go engine on GKE
CRM staff                      /
Ops console  ------------------->  cqrs-admin only

Engine, customer wait:  api -> orchestrator -> agent -> mcp -> tools
Tools, each a separate credential: intent, context, knowledge, health,
  decision, evidence (Drishti), guidance, model gateway (Neev), tickets

Off the wait:  Pub/Sub -> tickets, notify, learning, projections, indexer
Record:        Cloud SQL PostgreSQL + pgvector, Mumbai HA, Delhi replica
Hot keys:      Aerospike, Mumbai, replicated to Delhi
```

The agent has no database, no Drishti credential, and no Neev credential. Catalogue, rule, and fingerprint run before any model call. A payment status of anything other than "not debited" cannot offer a retry. A customer action is a route the channel already owns, plus a checked prefill. The channel performs MPIN, OTP, and UPI PIN.

Twelve modules are registered. A module with no approved use case stays off. A new channel is an adapter. A new product agent on the bank's orchestrator is out of scope for this engine, and this engine says so rather than answering.

## 3. Component count

### What this programme builds and runs

| Component | Count | Production shape |
|---|---:|---|
| Go workloads | 18 | 17 deployments always on, plus `cqrs-indexer` as a nightly job |
| Request-path and admin pods | 56 | 14 services × 3 in Mumbai and × 1 in Delhi |
| Learning and projection pods | 4 | 2 each, Mumbai, spot capacity |
| Notify pods | 2 | Mumbai, on demand. Async. A zone loss delays the notice, not a payment |
| Standing pods | 62 | 31 vCPU and 62 GiB requested |
| GKE Autopilot clusters | 2 | Mumbai active, Delhi warm |
| Cloud SQL instances | 2 | Mumbai HA, 4 vCPU / 16 GiB. Delhi read replica, same size, single zone |
| Aerospike machines | 6 | 3 in Mumbai, 3 in Delhi. `n2-standard-4`, 100 GiB SSD each |
| Pub/Sub topics | 6 | Case completed, ticket requested, RCA attach, watch due, notify, config published |
| Internal load balancers | 2 | One private door per region. The bank edge remains the customer door |
| BigQuery | 1 dataset | Summary tables only. Every job has a byte cap |
| Keys and secrets | 1 key ring | CMEK, Secret Manager. The customer-reference HMAC key lives here |

Fourteen services at three Mumbai pods: `cqrs-api`, orchestrator, agent, mcp, intent, context, knowledge, health, decision, evidence, guidance, model gateway, tickets, admin. Admin is in that set so the kill switch survives a zone.

### What this programme does not build

| Already in the bank | How CQR uses it |
|---|---|
| Mobile Banking and Internet Banking hosts | A module and a panel. The host screens stay theirs |
| Bank edge, WAF, device risk, channel session | The only customer door. CQR adds no second login |
| Neev | One private endpoint, called by the model gateway |
| Drishti | One safe-object call, by `cqrs-evidence`, and only when the gate says run |
| CRM and ServiceNow | The ticket systems. Writes go through the outbox |
| JIRA | Read by the learning plane. Never on the customer wait |
| Profile, payment status, name enquiry | Read APIs. Status is read once and not retried |
| Notification channel | Used later, by `cqrs-notify`, for "fix is live" and "cooling ended" |

New screens, from [CN-14](CN-14-Four-Month-Team.md): 9. Five staff pages and four assist states. The host screens are not rebuilt.

### What was considered and left out, because it would add cost without a control

| Left out | Why it stays out |
|---|---|
| A second hot store (Redis alongside Aerospike) | CN-D02. Two caches means two bills and two failure modes for the same keys |
| A separate vector database | pgvector on the PostgreSQL we already run. A second cluster waits on a measured search latency, not on a diagram |
| One microservice per module | Twelve modules are rows. A deployment per module would multiply the pod floor by the catalogue |
| A model call on the RCA attached to a ticket | The RCA is a template filled from the safe object |
| A log line, a case, or a Neev call per login | The API refuses a reason that is not a failure, a decline, a block, or Ask |
| A public IP, a Cloud NAT, a second WAF | Neev is private. The bank edge already terminates customers |

## 4. The infrastructure cost to show

Prices are Google Cloud list prices as of 26 November 2026, on demand, no enterprise discount. Rupees use ₹93 per dollar as an illustration, not a treasury rate. The line-by-line arithmetic is [CN-15](CN-15-Run-Cost.md). This section selects which of those lines is the production bill.

| | USD per month | Rupees per month |
|---|---:|---:|
| Two-pod floor, both regions. Survives a pod eviction | $3,407 | ₹3.17 lakh |
| **Production selection. Three zones in Mumbai, spot on the learning plane** | **$3,676** | **₹3.42 lakh** |
| Same selection for a year, on demand | $44,112 | ₹41.0 lakh |
| After a 1-year commitment on the pod floor and on Cloud SQL compute | $3,217 | ₹2.99 lakh |
| One non-production environment | $809 | ₹75,000 |

$3,676 is $3,407, plus $335 for the fourteen extra Mumbai pods, minus $67 because learning and projections run on spot. Spot on Autopilot is about 70 percent below the on-demand pod rate in the published price card. An eviction of those four pods delays a cluster build or a projection. It does not delay a customer who is waiting, and it does not delay a ticket.

### Where the $3,676 goes

| Line | USD per month | Share |
|---|---:|---:|
| Pods, 62 of them, plus two cluster fees | $1,562 | 42% |
| Aerospike, six machines | $1,159 | 32% |
| PostgreSQL, both regions | $870 | 24% |
| Pub/Sub, load balancer, keys, cross-region, indexer | $85 | 2% |

The computers that stay on regardless of help traffic are the pods and Aerospike, about $2,720. Pub/Sub at the known volume of 7,000 tickets a month is inside the free 10 GiB. The $7 in the CN-15 total is the 5 percent illustration, and it is inside the $85.

### Cost optimisation that a bank can defend

The optimisation is to commit to the floor and to refuse the meters that grow with logins. It is not to remove a zone or a region.

| Lever | Effect | When |
|---|---|---|
| Size the floor for a zone loss, not for 1.7 crore logins | The bill stays at $3,676 through the 5 percent help-rate illustration, about 10 requests a second. The old LLD minimums, written for an assumed rate, add about $930 in Mumbai alone and change no outcome at these volumes | Now |
| 1-year committed use on the 58 on-demand pods | 20 percent off CPU and memory, the ratio on the published 1-year price card. Saves about $276 a month. Cluster fees are not included | Now. These pods run even when help traffic is near zero, so the commitment matches the floor |
| 1-year committed use on Cloud SQL compute | 25 percent off vCPU and memory, the ratio on the published 1-year price card. Saves about $182 a month. Disk and backups are not included | After Phase 0 confirms the 4 vCPU shape stays. A commitment before that measurement locks a size the load test might still shrink |
| 3-year commitments | A further step, to about $2,705 a month on the same shape | Only once the help rate has been measured and the floor has been stable. CN-D01 says that rate is not known today |
| Spot for learning and projections | About $67 a month | Now |
| One shared non-production environment | $809 a month. Dev, SIT, and UAT share it until UAT must be isolated, which adds a second $809. Preprod uses the same shape with Neev and Drishti stubbed | Now. Five full copies of production would cost more than production |
| Catalogue before the model, template instead of a retry, no `DATA_READ` audit, no log line per login | Keeps Neev, logging, and BigQuery off the login rate. Logging every login would be about $460 a month of log storage alone, before the sixteen other services | In the design |

The two commitment ratios are the Iowa card applied to the Mumbai list rate, because the regional selector on the pricing pages does not render in text. Procurement replaces them with the Mumbai SKU and with the bank's enterprise discount. The discount comes off $3,676. It is not a reason to redesign.

### Spend that is not a candidate for cutting

| Kept | What it buys |
|---|---|
| Three zones in Mumbai | A zone can be lost and the customer path stays up. Two pods can land in the same zone |
| Delhi warm, one pod each, plus the SQL replica and three Aerospike machines | The recovery design. Target is 5 minutes of data and 30 minutes to be back. Those numbers are targets until the drill in section 7 records them |
| Aerospike, three machines per region | One machine can be lost without losing the banner, the kill switch, or the idempotency keys |
| Cloud SQL high availability in Mumbai | A zone loss does not take the system of record with it |
| CMEK, private Neev, no public addresses | Data stays in India, and the model path is not a NAT on the internet |
| Maker-checker, 10 percent cohort, confidence below 60 held for a person | A bad sentence does not reach every customer on the strength of one publisher |

## 5. How it scales

Every Go service on the customer path is stateless. Capacity is added by pods, and the autoscaler watches in-flight requests, not CPU. A Go process at a few requests a second is idle, so a CPU target would either sit still or flap.

| Tier | How it grows | The ceiling in this design |
|---|---|---|
| Request-path pods | Horizontal. Minimum is the three-zone floor. A new pod is the unit of scale | The priced stress step is six pods per request-path service in Mumbai, about $1,244 a month above this bill. Past that waits on a measured rate |
| Delhi | Stays at one pod until a failover. It then scales on the same rule. It does not take traffic, and does not call Neev, while Mumbai is healthy | Warm, not a second active region |
| Cloud SQL | Vertical. The replica serves recovery and any read that can be stale by seconds. Customer writes stay on the primary | 4 vCPU / 16 GiB covers the 5 percent illustration. A larger machine waits on Phase 0 |
| Aerospike | The six machines absorb the banner read at login rate, a few hundred gets a second. Disk grows before a seventh machine does | Live keys, with TTLs. Not a session per customer |
| Pub/Sub and the learning plane | Consumers scale on backlog. The customer does not wait on them | Payload is ids and enums. Retention is one day |
| Neev | A daily token budget. When it is exhausted the template is served | The budget is the scale limit. A retry is not |
| The API | When in-flight work hits the ceiling, the API sheds to the template and the complaint route and returns a code the client already handles | A shed is a paged metric. It is the protection for an unmeasured peak |

The help-request rate is unmeasured. [CN-08](CN-08-Scale-Cost-Logging.md) gives the calculator: 0.1, 1, and 5 percent of logins are 0.2, 2, and 10 requests a second. The $3,676 floor covers all three. The 500-requests-a-second figure in the older design is a stress test, not a forecast, and it is not what the system is built to run at every day.

## 6. Banking standard

This is the engineering design. CISO, DPO, and Compliance still sign the production mapping. [CN-07](CN-07-Security-PII.md) says the same thing. The table is the status of each control a reviewer of a banking system will look for.

| Control | Status in this design |
|---|---|
| Payment data stored in India. RBI, 6 April 2018 | In the design. Mumbai and Delhi only, including Neev calls |
| No second payment authenticator. RBI Digital Payment Security Controls, 2021 | In the design. MPIN, OTP, and UPI PIN stay on the host screen |
| Do not debit twice. Limited-liability directions, 2017, and the failed-transaction TAT, 2019 | In the design. Status is read once. Only "not debited" may offer another rail. The dispute waits for the scheme clock and for consent |
| IT governance: maker-checker, audit, two regions, split roles. RBI, 7 November 2023 | In the design. An author cannot publish their own draft. A money use case needs a second approver. Admin changes are audited |
| Outsourcing stays on the bank's vendor register, processing in India. RBI, 10 April 2023 | In the design for GCP and Neev. The register entry is the bank's |
| Security and admin logs kept 180 days in India. CERT-In, 28 April 2022 | In the design. The SOC reports incidents. Application success traces are sampled, because the case row is the record |
| Purpose limitation and a path to erasure. DPDP Act, 2023 | In the design. Erasure tokenises direct identifiers and does not rewrite a frozen sentence inside the retention window. The DPO confirms the retention number |
| No card data. PCI scope stays out | In the design. PAN, CVV, and PIN are rejected if they appear |
| A person is accountable for a model decision that is uncertain. RBI FREE-AI, 2025 | In the design. Below 60 percent confidence a person classifies the cluster. The customer can always reach the complaint route. The staff trace explains the decision |
| One grievance clock. Integrated Ombudsman | In the design. Dedup is one complaint, one clock, one external ticket. The due time itself is Compliance's number |
| Least privilege | In the design. One workload identity per service. The agent holds none of the data-store or model credentials |
| Encryption and keys | In the design. TLS, CMEK, secrets in Secret Manager. Customer references in Aerospike are an HMAC |
| Change does not reach everyone at once | In the design. 10 percent, then 100 percent after 48 hours if containment stays at or above 60 percent and complaints do not spike |
| Fail closed | In the design. Paste, sanitiser, rate limit, a missing Aerospike, a missing status, a low-confidence cluster |
| Prompt injection | In the design. The paste is parsed by code and dropped. The model cannot add a tool or change a limit. The abuse prompt blocks publish |
| Recovery | Designed, not yet drilled. Two regions, HA database, replicated hot store. The drill that records the recovery point and the recovery time is an open item |
| Cost as a control, not an afterthought | In the design. Section 4. The meters that would grow with logins are switched off |

Release gates that have to be green before a module is switched on are in [CN-12](CN-12-Traceability-and-Validation.md) section 5. They include the cross-customer test, the payment-status matrix, the forbidden-term scan, and the kill switch.

## 7. What is covered, and what is still with an owner

Covered, and ready to show:

- The architecture, the planes, and the failure behaviour.
- The component count: 18 workloads, 62 pods, 2 clusters, 2 databases, 6 topics, 6 Aerospike machines.
- The production cost: **$3,676 a month** on demand. A 1-year commitment on the pod floor brings it to about **$3,400**. Adding the database commitment, after Phase 0 confirms the 4 vCPU shape, brings it to **$3,217**.
- The scale path, including the point at which more money is required ($1,244 a month for the stress step, and only after a measurement).
- The banking controls in section 6, other than the drill and the numbers an owner still has to set.

Still with an owner, and not papered over. The full questions are in [CN-13](CN-13-Questions-for-Owners.md).

| Still open | Owner |
|---|---|
| The grievance due time | Compliance |
| Whether CRM has a non-grievance type for a self-resolved journey | CRM |
| Whether Neev retains prompts for training | Neev |
| The complaint-spike multiple that pauses a cohort | Product |
| Production cooling hours and rupee caps. The prototype numbers are fixtures | Product and risk |
| Which JIRA projects the poll may read | Engineering |
| The device-risk flag names for the remote-access pattern | Channel and fraud |
| The help-request rate | Channel telemetry, before any scale-up |
| A disaster-recovery drill that records recovery point and recovery time | Production engineering |
| Whether the statement service will email the registered address on the customer's behalf | Statements |

Until those come back, engineering does what [CN-13](CN-13-Questions-for-Owners.md) already says: modules stay off without an approved use case, self-resolved stays inside CQR, the floor stays at the shape in this note, and nothing is scaled up "to be safe".
