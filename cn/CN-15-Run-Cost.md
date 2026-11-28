# What the whole system costs to run

This is the monthly Google Cloud bill for the **entire production system** in the concept-note architecture: all 18 Go workloads, both India regions, PostgreSQL, Aerospike, Pub/Sub, logging, and the small platform pieces around them. It is the cost of keeping that system standing. A login does not pass through it, so 1.7 crore logins a day are not a line on this bill.

Prices are Google Cloud list prices, on-demand, with no committed-use discount and no enterprise agreement. A bank agreement is usually lower. Neev, Drishti, CRM, ServiceNow, and the bank edge are outside the total. Salaries are in `CN-14-Four-Month-Team.md` and are not turned into rupees here.

| | |
|---|---|
| Regions | Mumbai (`asia-south1`) active. Delhi (`asia-south2`) warm standby. |
| Hours in a month | 730 |
| Rupee illustration | ₹93 per US dollar, so the figure can be read in lakhs. This is not a treasury rate. |
| Priced on | 26 November 2026 |

## The number

| | USD | Rupees at ₹93 |
|---|---:|---:|
| Production, both regions, entire system, per month | **$3,407** | **₹3.17 lakh** |
| The same footprint for a year | $40,884 | ₹38.0 lakh |
| One non-production environment, per month, while the system is being built | $809 | ₹75,000 |
| Four months of that non-production environment | $3,237 | ₹3.01 lakh |

**$2,453** of the production month is computers that stay on whether or not a customer asks for help: the pods and the Aerospike machines. PostgreSQL is **$870**. At the volumes this design actually produces, Pub/Sub, logging, and BigQuery stay in the single digits or at zero.

The $3,407 is the two-pod Mumbai floor. The figure to take to management is in [CN-16-Coverage-for-Management.md](CN-16-Coverage-for-Management.md): three pods on each request-path service in Mumbai, so one zone can be lost, and spot capacity for the learning plane. That selection is **$3,676 a month** on demand.

## Why 1.7 crore logins are not the bill

| What happens 1.7 crore times a day | What this system does | Effect on this bill |
|---|---|---|
| A customer logs in | No case is opened. No pod is added. No Neev call. No log line. The API refuses a reason that is not a failure, a decline, a risky-app block, or Ask. | None |
| The app may read the outage banner | One cached read of a live key. It does not start the assistant. | Already inside the Aerospike machines below |
| An investigation ticket is raised | 7,000 a month, about 233 a day | One small Pub/Sub message and one database row |

The help-request rate is not in the brief and not in the prototype. `CN-08-Scale-Cost-Logging.md` keeps three illustrations (0.1, 1, and 5 percent of logins) and labels them as a calculator, not a forecast. The floor in this file still covers the 5 percent illustration, which is about 10 requests a second. The old 500-requests-a-second ceiling is a stress case, priced separately below, and it is not the bill.

## Pods, CPU, and memory

Go services run on GKE Autopilot. Google bills the CPU, memory, and ephemeral disk each pod **requests**, per second. The requests below are the standing size. At a few help requests a second a Go process is idle inside that request, and the autoscaler stays at the minimum.

Mumbai Autopilot list price, compiled 23 November 2026 from the regional SKU: **$0.0534 per vCPU-hour**, **$0.0059 per GiB-hour**. Ephemeral SSD is the Iowa list rate of $0.0001389 per GiB-hour times the same 1.20 Mumbai ratio, **$0.0001667 per GiB-hour**. Cluster management is **$0.10 per cluster-hour**. Delhi pods are priced at the Mumbai rate; confirm the Delhi SKU before a purchase order. Sources: [GKE pricing](https://cloud.google.com/kubernetes-engine/pricing) and the Mumbai compilation at [cloudcostcompare](https://cloudcostcompare.net/compare/container-pod-compute/).

The official pricing page lists Mumbai and Delhi, and the text of that page returns the Iowa cells ($0.0445 and $0.0049225) because the region selector does not render. Mumbai is exactly 1.20 times those Iowa cells. That is the rate used here.

Every always-on pod requests **0.5 vCPU, 1 GiB of memory, and 1 GiB of ephemeral disk**. One such pod costs **$23.92 a month**: $19.49 of CPU, $4.31 of memory, $0.12 of disk.

The GKE free-tier credit of $74.40 a month, one Autopilot cluster per billing account, is **not** subtracted. A bank billing account already spends that credit on another cluster.

| Service | What it is for | Mumbai pods | Delhi pods | vCPU requested | Memory requested |
|---|---|---:|---:|---:|---:|
| `cqrs-api` | Front door, paste scan, banner | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-orchestrator` | Case, dedup, deadline | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-agent` | One resolution episode | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-mcp` | The only tool door | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-intent` | Catalogue, then rules, then a model only on a miss | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-context` | Profile, payment status, payee checks | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-knowledge` | Approved answers | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-health` | Cached health | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-decision` | Rules, payment gate, RCA gate | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-evidence` | The only caller of Drishti | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-guidance` | The sentence the customer sees | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-model-gateway` | The only caller of Neev | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-tickets` | CRM and ServiceNow | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-admin` | Approvals, kill switch, modules | 2 | 1 | 1.5 | 3 GiB |
| `cqrs-learning` | Clusters, JIRA poll, containment | 2 | 0 | 1.0 | 2 GiB |
| `cqrs-projections` | Reads summary tables, writes the health cache | 2 | 0 | 1.0 | 2 GiB |
| `cqrs-notify` | "Fix is live", cooling ended, watch result | 2 | 0 | 1.0 | 2 GiB |
| `cqrs-indexer` | Batch embeddings. A job, not a standing pod | 0 | 0 | — | — |
| **Standing** | | **34** | **14** | **24.0 vCPU** | **48 GiB** |

Mumbai runs two pods so one can be evicted and the service stays up. Delhi runs one pod of each service that must answer during a failover, which is the warm-standby shape in the HLD: Delhi does not take customer traffic and does not call Neev until failover. Learning, projections, and notifications restart in Delhi if Mumbai is lost. They do not sit idle in both regions. Two pods in Mumbai survive a pod eviction. A third pod per request-path service, so a whole zone can be lost, is priced in the sensitivity section.

| Pod bill | Arithmetic | USD per month |
|---|---|---:|
| CPU | 24 vCPU × $0.0534 × 730 | $936 |
| Memory | 48 GiB × $0.0059 × 730 | $207 |
| Ephemeral disk | 48 GiB × $0.0001667 × 730 | $6 |
| Two Autopilot clusters | 2 × $0.10 × 730 | $146 |
| **Pods** | 48 × $23.92, plus the two cluster fees | **$1,294** |

The nightly indexer, half a vCPU and 1 GiB for about two hours, is **$2** and is a separate line in the total.

## Aerospike

The hot store from `CN-06-Data.md`: banner, module switches, the live rule, rate limits, and idempotency. One cluster in Mumbai, replicated to Delhi. It holds live keys. It does not hold a session for each of the 5.5 crore customers. The banner read at login rate is a few hundred gets a second, which this shape absorbs without a larger machine.

Three machines in each region, so one machine can be lost without losing the keys. Machine type `n2-standard-4`: 4 vCPU, 16 GiB. On-demand list price in both India regions, 25 November 2026: **$0.2333 per hour**. SSD persistent disk in Mumbai: **$0.204 per GiB-month**. Boot disk is 20 GiB of balanced persistent disk at **$0.12 per GiB-month**.

| Piece | Size | USD per month |
|---|---|---:|
| 6 machines × $0.2333 × 730 | 24 vCPU and 96 GiB across both regions | $1,022 |
| Data disk | 100 GiB SSD × 6 | $122 |
| Boot disk | 20 GiB balanced × 6 | $14 |
| **Aerospike** | one machine is $193, all in | **$1,159** |

100 GiB a machine is headroom. The live key set is much smaller than that, and the disk price is linear if it is cut. These machines are costed at Compute Engine list price. If the same nodes are requested as an Autopilot hardware-selected pool, Google adds a management premium on top of this line. Read that SKU before the number goes into a purchase request.

## PostgreSQL

Cloud SQL for PostgreSQL, Enterprise edition, the system of record for cases, sentences, tickets, rules, and embeddings. The shape is 4 vCPU and 16 GiB, highly available in Mumbai, with a single-zone read replica of the same size in Delhi, matching the regional primary and cross-region replica in `CN-06-Data.md`. That shape covers the sensitivity table in `CN-08-Scale-Cost-Logging.md`, including the 5 percent illustration of about 10 requests a second.

Mumbai rates below are the compiled regional SKU, which is 1.20 times the Iowa cells the Cloud SQL pricing page returns in text ($0.0413 and $0.007). HA is double the single-zone rate, which is Google's own rule. Delhi is taken at the same single-zone rate. Source: [Cloud SQL pricing](https://cloud.google.com/sql/pricing) and the Mumbai compilation at [cloudcostcompare](https://cloudcostcompare.net/compare/db-relational/).

| Rate used | USD |
|---|---:|
| Single-zone vCPU | $0.0496 per hour |
| Single-zone memory | $0.0084 per GiB-hour |
| HA vCPU | $0.0992 per hour |
| HA memory | $0.0168 per GiB-hour |
| Single-zone SSD | $0.204 per GiB-month |
| HA SSD | $0.408 per GiB-month |
| Backups | Iowa $0.000109589 per GiB-hour × 1.20 |

| Piece | USD per month |
|---|---:|
| Mumbai, HA, 4 vCPU | $290 |
| Mumbai, HA, 16 GiB | $196 |
| Mumbai, 200 GiB HA SSD | $82 |
| Delhi read replica, 4 vCPU | $145 |
| Delhi read replica, 16 GiB | $98 |
| Delhi replica disk, 200 GiB | $41 |
| Backups, 200 GiB | $19 |
| **PostgreSQL** | **$870** |

The unrounded sum is $870.43.

200 GiB is the starting allocation. A case row is about 2 KB. At the 5 percent illustration that is roughly 50 GiB of new rows a month before old months are dropped. At the 1 percent illustration it is about 10 GiB a month. The disk grows with help requests, and monthly partitions are what keep it from growing with the number of customers.

## Pub/Sub

Six topics, from `CN-11-Contracts.md`: `cqrs.case.completed`, `cqrs.ticket.requested`, `cqrs.rca.attach`, `cqrs.watch.due`, `cqrs.notify.requested`, and `cqrs.config.published`. Price, the same in every region: **$40 per TiB** after the first 10 GiB of throughput in a month. Storage of retained messages is **$0.27 per GiB-month**. There is no per-message charge. Source: [Pub/Sub pricing](https://cloud.google.com/pubsub/pricing).

| Traffic | Throughput in a month | USD |
|---|---|---:|
| The 7,000 investigation tickets, a few 2 KB messages each, published and delivered | Under 1 GiB | $0 |
| Illustration: 5 percent of logins become a help request (8,50,000 a day), and each one publishes two 2 KB events that are each delivered once | 195 GiB. After the 10 GiB free allotment, 185 GiB. | **$7** |

195 GiB is `8,50,000 × 30 × 2,048 × 4 / 1024³`. The 4 is two publishes and two deliveries. One day's retention of that stream is about 6 GiB and about $2 of storage; subscribers that keep up, with the one-day retention the HLD already sets, stay near the $7. The production line uses **$7**, which is the high illustration. The known ticket volume is inside the free allotment.

## Logging, traces, and BigQuery

| Policy in `CN-08-Scale-Cost-Logging.md` | Volume | USD per month |
|---|---|---:|
| No log line per login. No database-read audit. Success traces sampled. The case row is the record. Security and admin logs kept. | A few GiB, inside the 50 GiB free allotment per project. Retention past 30 days on that small security bucket is cents. | **$0** |
| BigQuery, projections only, each job capped with `maximum_bytes_billed` | Stays inside the 1 TiB monthly free on-demand query allotment while the cap is held | **$0** |
| A design this file refuses: one 2 KB log line for every login | 973 GiB a month. After 50 GiB free, at $0.50 per GiB | about $460 |

Cloud Logging is $0.50 per GiB after the first 50 GiB per project per month, and $0.01 per GiB-month for retention past 30 days. The `_Required` audit bucket is not charged. Source: [Observability pricing](https://cloud.google.com/products/observability/pricing). Metrics for 48 pods sit inside the Cloud Monitoring free allotment. Confirm that when the dashboards are built.

## The rest of the platform

| Piece | USD per month | What the allowance covers |
|---|---:|---|
| Internal load balancer, one in each region | $40 | The bank edge already terminates customer traffic. These are the private doors. |
| Keys and secrets | $15 | A handful of Cloud KMS keys and Secret Manager secrets, including the HMAC key for Aerospike customer references. The real invoice for this line is a few dollars. $15 is the ceiling used in the total. |
| Mumbai to Delhi | $20 | Database shipping and Aerospike replication of live keys. An allowance. At the help rates in the sensitivity table the bytes are smaller than this. |
| Cloud NAT | $0 | Neev is a private endpoint. There is no public model path and no NAT. |
| Nightly indexer | $2 | Half a vCPU and 1 GiB, about two hours a night, through the model gateway. The Neev tokens for that job are on the Neev price card, not here. |

## The whole production bill

| Line | USD per month |
|---|---:|
| Pods, 48 of them, 24 vCPU, 48 GiB, two clusters | $1,294 |
| Aerospike, 6 machines, 24 vCPU, 96 GiB | $1,159 |
| PostgreSQL, both regions, 200 GiB and backups | $870 |
| Pub/Sub, at the 5 percent illustration | $7 |
| Logging and BigQuery, as designed | $0 |
| Load balancer | $40 |
| Keys and secrets | $15 |
| Cross-region allowance | $20 |
| Nightly indexer | $2 |
| **Total** | **$3,407** |

The rounded lines sum to $3,407. The unrounded arithmetic is $3,407.41. At ₹93 that is **₹3.17 lakh a month** ($3,407 × 93) and **₹38.0 lakh a year** ($3,407 × 12 × 93).

## If the floor is raised later

The $3,407 does not move at the 0.1, 1, or 5 percent illustrations. Those are 0.2, 2, and 10 requests a second. The pods above are already awake.

| Change | What it adds | USD per month on top of $3,407 |
|---|---|---:|
| Three pods in Mumbai on the 14 request-path services, so one zone can be lost | 14 pods, 7 vCPU, 14 GiB | $335 |
| The old LLD minimums turned back on in Mumbai only (73 pods, including 6 to 8 on the request path) | 39 pods above this file's Mumbai floor | about $930 |
| The retired stress ceiling, request-path services in Mumbai raised from 2 pods to 6 | 52 pods, 26 vCPU, 52 GiB. PostgreSQL would also need a larger machine, and that step waits on a measured rate. | $1,244 for the pods |
| A service mesh sidecar requested at 0.1 vCPU and 128 MiB on each of the 48 pods | The HLD asks for the sidecar request to be explicit. An ambient mesh does not add this line. | $214 |

The LLD minimums were written when the help rate was assumed. `CN-08-Scale-Cost-Logging.md` retired that assumption. This file prices the small floor. The rows above are what it costs to put the old floor back.

## While it is being built

One non-production environment, one region, one pod of each of the 17 always-on services, one Aerospike machine, and a 2 vCPU / 8 GiB database with 50 GiB of disk:

| Piece | USD per month |
|---|---:|
| 17 pods and one cluster | $480 |
| One Aerospike machine | $193 |
| PostgreSQL, 2 vCPU, 8 GiB, 50 GiB | $136 |
| **Non-production** | **$809** |

Four months of that environment, which matches the build in `CN-14-Four-Month-Team.md`, is **$3,237**. Load tests stub Neev and Drishti, so a test does not create a model bill. Dev, SIT, and UAT do not hold a production Neev key.

## Left out of the $3,407

| Left out | Why a rupee figure here would be the wrong document |
|---|---|
| Neev chat and embeddings | The price card belongs to the Neev owner. Customer calls happen only when the catalogue, the rule, and the fingerprint all miss. The RCA sentence on a ticket is a template. Staff drafts are a few hundred a month. The gateway enforces a daily token cap and serves the template when the cap is hit. |
| Drishti | Bank platform. This system calls it at most once per investigation, 7,000 times a month at the top. |
| CRM, ServiceNow, JIRA, the Mobile Banking app, the bank edge and WAF | Already paid for. This system adds calls. |
| Google support, tax, and the enterprise discount | Apply the discount to the $3,407 when procurement has the rate. The discount usually matters more than the support line. |
| Salaries | Seven people for four months are a build cost. They are not an infrastructure SKU. |
