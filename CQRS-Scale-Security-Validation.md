# Scale, security, and banking-control validation

Reviewed on 19 November 2026 against the concept note, HLD v1.4, the LLD, the MCP service catalogue, the end-to-end architecture, and the complete diagram. This is a design review. It is not a legal opinion and it is not a penetration test. Compliance, the CISO, and the DPO still sign the production mapping.

## Verdict

The chain can be plugged into Mobile Banking and Net Banking for 5 crore customers and 2 crore daily logins. The shape was already the industry shape for this problem: one agent, one tool door, reads before advice, models behind a gateway, raw logs behind a sanitiser, and tickets off the customer wait.

Two figures in the previous draft would have made that plug-in unsafe, and they are now corrected in HLD v1.4:

| Earlier figure | Why it does not survive 2 crore logins | What the design uses now |
|---|---|---|
| 1.5 crore daily logins, 7.5 lakh help requests | The bank's figure is 2 crore logins. Five percent of that is 10 lakh help requests a day | 5 crore customers, 2 crore logins, 10 lakh help requests as the design point |
| 100,000 requests/s through the query plane | That is about 400 times the help-path peak. Sizing the agent, Postgres, Neev, and the payment-status API for it would stampede core reads during an outage | 100,000 requests/s is only the cached banner and the kill-switch text. The resolution chain is sized at 500 requests/s, autoscales to 1,000, and then sheds to a template |

## Arithmetic

These are design targets, not measurements. Phase 0 has to confirm the 2–5 % band from channel telemetry before anyone treats 500 requests/s as observed traffic.

| Quantity | Figure | How it is obtained |
|---|---|---|
| Customers | 5 crore | Given |
| Logins per day | 2 crore | Given. About 231 logins a second on average |
| Help requests per day | 10 lakh | High end of the 2–5 % assumption. The other 95 % of logins never enter CQRS |
| Average help rate | about 12 requests/s | 10 lakh / 86,400 |
| Peak-hour help rate | about 56 requests/s | 20 % of the design day inside one hour |
| Spike | about 220 requests/s | Four times the peak-hour average |
| Resolution-chain size | 500 requests/s, headroom to 1,000 | Above the spike, so a bad hour does not page the status API into a retry storm |
| Banner | 100,000 requests/s | Edge cache. No agent, no Neev, no status read, no new incident |
| Neev calls | at most 50,000 a day | Five percent of help requests, and only after catalogue, rules, fingerprint, and the local classifier miss |

A generative call on every help request, with a long prompt and a retry, is on the order of 4–5 billion tokens a day. That design is rejected. Catalogue and templates carry the common path.

## How it plugs into the two channels

The SDK sits inside the existing Mobile Banking and Net Banking apps. It does not add a login, a WAF, or a device-risk engine. Those stay on the bank edge the apps already use.

| Channel moment | What happens |
|---|---|
| Login, splash, balance, payment submit, card authorisation | No call to `cqrs-api`. The money path does not wait on the assistant |
| Customer opens Ask Now | REST to `cqrs-api` with the live channel JWT. Product header `MBR` or `NB` is set by the app. A customer id typed into the body is ignored |
| The channel already has a failure event | The same resolve call, with the correlation id the journey already carries |
| CRM staff | Release 1. Staff audience. CRM entitlement, then the case check |
| AI Banking | Release 2. One A2A link into the orchestrator. Origination returns `OUT_OF_SCOPE` |
| CQRS is down or slow | The app shows its own safe string and a complaint link. The SDK does not retry in a loop |

A deep link is a route id the channel already owns. The model does not invent a URL.

## What already met the bar

- One agent and one MCP server. The agent has no database, Drishti, or Neev credential.
- Payment status is read before any retry sentence. Pending, unknown, reversed, and a failed status read say do not pay again.
- The sentence shown to the customer is frozen. A later template does not rewrite it. The grievance clock starts once.
- Raw logs, pod names, and stack traces stay in Drishti. The customer plane receives a safe category or nothing.
- Neev is private, in region, and called only by `cqrs-model-gateway`. Prompt text is not stored. A budget breach serves the template.
- Data at rest uses customer-managed keys. Service-to-service traffic is mTLS. Pods have no public address. Egress is an allow-list.
- Regions are asia-south1 and asia-south2. The standby does not call Neev while idle. Proposed recovery point is 5 minutes and proposed recovery time is 30 minutes, both still to be proved by a drill.
- Audit of decisions stays. Workload data-read audit logs stay off, because an audit row per SQL read at this volume costs more than the read and does not improve the control. Admin activity logs stay on.
- No full card number, CVV, OTP, MPIN, or password in prompts, embeddings, or tickets.

## What changed in this review

- Scale baseline in the HLD, the LLD load test, the end-to-end note, the topology note, and the MCP note.
- The 100,000 request/s test is now a banner-cache test. The resolution-chain test is 1,000 requests/s.
- Maker-checker. The person who drafts a template, a catalogue change, a tool allow-list change, a banner, or the kill switch cannot approve it. Auditor is read-only. Break-glass is time-bound and pages the SOC.
- The SDK call rule is now explicit, so a team cannot "plug Ask Now into login" and turn 2 crore sessions into 2 crore agent calls.

## Banking and RBI controls the design is built to support

This table is the engineering response. It does not replace the compliance sign-off named in the HLD.

| Control | What the architecture does |
|---|---|
| Digital Payment Security Controls, 2021 | Payment authentication is unchanged. CQRS cannot post, reverse, or re-initiate a payment |
| Limited liability in unauthorised electronic banking transactions, 6 July 2017 | The customer is not told to pay again while debit state is open or unknown. The frozen sentence is the record of the advice |
| Harmonised turnaround for failed transactions, 20 September 2019 | Reversal clocks stay in the payment scheme. CQRS reads status and does not invent a reversal |
| Storage of payment system data, 6 April 2018 | Case data, audit, and model calls stay in India. There is no public model endpoint |
| IT Governance, Risk, Controls and Assurance, 7 November 2023 | Maker-checker, audit of admin changes, BCP across two India regions, access split by role |
| Outsourcing of IT Services, 10 April 2023 | GCP and Neev sit on the bank's vendor register. Processing stays in India. The Neev contract must forbid training on these prompts; that confirmation is still an open assumption |
| CERT-In directions, 28 April 2022 | 180 days of security and audit logs in India. The bank SOC reports incidents. CQRS does not run a second reporting desk |
| DPDP Act 2023 | Purpose is limited to resolving the customer's own issue. Erasure tokenises direct identifiers and does not rewrite the frozen sentence inside the retention window. A legal hold blocks erasure |
| PCI DSS | No PAN or CVV. Card references are tokens |
| RBI FREE-AI report, 2025 | A trace explains the decision. A person approves low-confidence and high-impact tickets. The customer can always reach a human |
| Integrated Ombudsman Scheme | Raise a complaint starts the bank's grievance clock once and offers a human path |
| OWASP and STRIDE, as used in HLD §15.3 | Forged tokens, cross-customer reads, prompt injection, and ticket storms each have a named control |

## Network, performance, and RBAC

| Topic | Standard applied |
|---|---|
| Network | Private GKE, network policy per namespace, TLS 1.2 or newer at the edge, mTLS in the mesh, egress only to CRM, ServiceNow, the bank notification API, Neev over Private Service Connect, and the bank's status and rules APIs. No Cloud NAT path to a public model |
| Performance | Functional help within 1.5 s at P95. Known technical within 2.5 s. A gated safe RCA within 6 s or the request becomes async. Status has no retry. Neev has no retry on timeout. These budgets are for the help panel. They are not added to payment submit |
| RBAC | Customer sees only their own case. Staff need a CRM entitlement and then pass the case check. Operator drafts. Approver publishes. Auditor reads. Admin changes that affect customers are dual-controlled. The tool list is fixed; the agent cannot add a payment tool |
| Abuse | Per-customer, per-device, and global limits. An outage collapses to the banner so one module cannot open a lakh of incidents |

## Still owned outside this repository

- The grievance due time, set by Compliance.
- The Neev owner's written confirmation that prompts are not retained and not used for training.
- Phase 0 measurement of what share of the 2 crore logins actually become help requests.
- A DR drill that records the recovery point and recovery time.
- CISO acceptance of workload data-read audit logs remaining off, with admin activity logs remaining on.
