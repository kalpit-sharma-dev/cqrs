# Concept-note architecture

Refinement of the CQR architecture on `kalpit/cqrs-mcp-microservice-hld-d8bb`, written only as new files in `cn/`. No existing file in the repository is modified.

| | |
|---|---|
| Product source | Photographs of `HDFC_CQR_AI_Assit.html` in this folder (`IMG_1545.jpeg` through `IMG_1596.jpeg`). Title on the prototype: CQR Agent, AI Assist for Mobile Banking. The capability map in that file says nine capabilities from the concept note. |
| Prior design | HLD v1.4, LLD, MCP note, service guide, scale validation, scope-workbook guide, and the other markdown on this branch. Those files still stand. This set says what changes once the prototype is taken as the product statement. |
| Stack for this refinement | React Native for the Mobile Banking assist module. Go for every CQR service. PostgreSQL with pgvector for the system of record and embeddings. Aerospike for the hot key-value tier. GCP. Neev chat and Neev embeddings, private and in region, through one model gateway. |
| Volume that is given | 5.5 crore customers. 1.7 crore daily logins. 7,000 investigation tickets a month. |
| Volume that is not given | How many logins become a help request. That rate is not in the prototype and not in the brief. It is not used as a design fact. |

The prototype footer says the names, amounts, error codes, JIRA keys, policy limits, and percentages on the screen are illustrative and must be validated with product, risk, and compliance. This set keeps that rule. Those values are fixtures for the seven journeys. They are not production parameters.

## How to read it

| File | What it decides |
|---|---|
| [CN-01-Prototype-Extract.md](CN-01-Prototype-Extract.md) | What the HTML actually contains: capabilities, sources, modules, journeys, ops console, codes, rules. |
| [CN-02-Reconciliation.md](CN-02-Reconciliation.md) | What the prior design keeps, what the prototype adds, and the conflicts that are closed here. |
| [CN-03-Target-Architecture.md](CN-03-Target-Architecture.md) | The target system: callers, planes, services, and the path from a channel event to a sentence or a ticket. |
| [CN-04-Frontend.md](CN-04-Frontend.md) | React Native assist module, Internet Banking panel, AI Banking contract, ops console. |
| [CN-05-Backend.md](CN-05-Backend.md) | Go services, MCP tools, and the request path. |
| [CN-06-Data.md](CN-06-Data.md) | PostgreSQL, Aerospike, retention, and what is never stored. |
| [CN-07-Security-PII.md](CN-07-Security-PII.md) | Trust boundaries, PII inventory, prompt injection, and the regulatory controls the design is built to support. |
| [CN-08-Scale-Cost-Logging.md](CN-08-Scale-Cost-Logging.md) | Arithmetic from the given volumes, latency, cost, and the logging policy. |
| [CN-09-Journeys.md](CN-09-Journeys.md) | The seven prototype journeys as buildable specifications. |
| [CN-10-Ops-Auto-RCA.md](CN-10-Ops-Auto-RCA.md) | Error intelligence, use-case registry, JIRA proposals, and sanitised RCA on the investigation ticket. |
| [CN-11-Contracts.md](CN-11-Contracts.md) | API, action, event, and safe-RCA shapes. |
| [CN-12-Traceability-and-Validation.md](CN-12-Traceability-and-Validation.md) | Every prototype element mapped to a component, and the checks that must pass before a module is switched on. |
| [CN-13-Questions-for-Owners.md](CN-13-Questions-for-Owners.md) | The decisions still open, written as questions each owner can answer, and what engineering will do until they reply. |
| [CN-14-Four-Month-Team.md](CN-14-Four-Month-Team.md) | The people and the screens for a four-month build, and what that release does not include. |
| [CN-15-Run-Cost.md](CN-15-Run-Cost.md) | The monthly GCP bill for the whole running system: every pod's CPU and memory, Aerospike, PostgreSQL, Pub/Sub, and the lines that stay at zero. |
| [CN-16-Coverage-for-Management.md](CN-16-Coverage-for-Management.md) | The page for management: component count, the production infra shape, the cost to show, and the banking controls that are in the design. |
| [CN-17-Service-Detail.md](CN-17-Service-Detail.md) | What each of the eighteen services does: features, calls, data, failure, and the technical bounds. |
| [CN-18-E2E-Sequence.md](CN-18-E2E-Sequence.md) | One customer case, drawn end to end, with every component on the picture. |
| [CN-19-CQRS-and-AI-Banking.md](CN-19-CQRS-and-AI-Banking.md) | How CQR stays its own product beside AI Banking, including the one-window rule. |

## Binding decisions added by this set

The prior decisions DD-01 through DD-21 stay in force except where a row below names the figure it replaces. New decisions are numbered CN-D so the HLD numbering is left untouched.

| ID | Decision |
|---|---|
| CN-D01 | The volume baseline is 5.5 crore customers, 1.7 crore daily logins, and 7,000 investigation tickets a month. This replaces the 5 crore and 2 crore figures in HLD v1.4. A login is still not a resolution. The share of logins that become help requests is unmeasured and is not a sizing fact. |
| CN-D02 | The hot key-value tier is Aerospike. PostgreSQL remains the system of record. pgvector remains the embedding index. Memorystore Redis is not a second hot store for CQR. |
| CN-D03 | The nine capabilities in the prototype are the product. Twelve modules are registered. A module with no approved use case stays off, including loans, deposits, and investments, which the prototype lists and does not script. |
| CN-D04 | A customer action is an allow-listed route id plus a schema-checked prefill. The channel performs the step-up the journey already has. The agent has no payment, limit, or card-control write tool. |
| CN-D05 | JIRA is read by the learning plane. It is not the customer ticket system and it is not called while the customer is waiting. |
| CN-D06 | Pasted text is scanned by deterministic code and then dropped. The agent and Neev receive extracted fields or a rejection. They do not receive the raw paste. |
| CN-D07 | A new use case publishes to 10 percent of customers and expands to 100 percent only after 48 hours if in-session resolution stays at or above 60 percent and the complaint rate does not spike. The spike threshold is a product setting. |
| CN-D08 | On the learning plane, a cluster whose confidence is below 60 cannot be published by the agent. A person classifies it. The prototype enforces this in the error-intelligence screen. |
| CN-D09 | When a case cannot be resolved in session, the command plane opens the ticket and an async job attaches a sanitised RCA. Raw logs stay in Drishti. The customer receives the reference inside the response budget. The RCA follows onto the ticket. |
| CN-D10 | A self-resolved journey does not open a grievance. A CRM write for that outcome, if CRM has a non-grievance interaction type, does not start the grievance clock. |
| CN-D11 | The prototype's "behind the screen" trace is a staff view. The customer app renders the frozen sentence, the chips, and the route. |
| CN-D12 | One engine, four adapters: Mobile Banking (React Native), Internet Banking (web panel on the same contract), AI Banking (A2A), and CRM staff. The log selector stays `MBR` or `NB`. AI Banking is a caller, not a third log estate. |
| CN-D13 | The ops console is a staff web application on the bank IdP. It is not a screen in the customer app. |
| CN-D14 | Rupee limits, personas, error volumes, similarity percentages, and JIRA keys in the prototype are fixtures. Production values are rows in the rule and catalogue stores, approved by the owners named on each journey. |
| CN-D15 | Production request-path services run three pods in Mumbai, spread across the three zones. Delhi stays at one warm pod per service. Learning and projections may use spot capacity. The two-pod bill in CN-15 remains the eviction-only floor. The figure for management is the three-zone bill in CN-16. |
