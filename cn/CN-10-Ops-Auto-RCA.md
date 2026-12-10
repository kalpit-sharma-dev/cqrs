# Ops plane, learning, and auto RCA

The ops console is the prototype's second product surface. It is how capability 5, capability 6, and the "learn" step of the loop are operated. The auto-RCA attachment is how the 7,000 investigation tickets a month leave the queue with a cause an investigator can read, without putting raw logs on the ticket or in the model.

## 1. Error intelligence

```text
projection counts
    -> cluster builder
    -> class and draft          (neev.draft, staff budget)
    -> confidence
         >= 60 and class is functional, technical, or external
              -> approver may publish
         < 60 or class is unclassified
              -> needs a person to set the class
              -> publish stays off
    -> live use case at 10 percent
```

The match the prototype describes is against previous CQR cases, CRM resolutions, and approved JIRA defects. That match uses fingerprints and approved chunks. It does not read a raw log to draft a sentence.

A published cluster becomes a use case: module, code, class, template, owner hint, whether a ticket is allowed, whether an external queue is alerted. Journey answers and cluster answers are the same runtime. The source field on the live registry says which one it came from.

External class, as in the biller fixture and the UPI credit-pending fixture, alerts the owning queue and does not open an MB/NB ServiceNow incident.

## 2. Use-case builder

The operator submits plain language. `neev.draft` returns a structured case the operator edits. The structure is the one the prototype's renderer already shows:

| Field | Required |
|---|---|
| Module | Yes, and it must be a registered module |
| Trigger | Event reason, code, and conditions |
| Customer sentence | A template, or a draft that becomes a template on approval |
| Actions | Route ids from the allow-list, or command ids from the command list |
| Guardrails | Always: no full account or card number in the sentence, paste scanned, nudge at most once per session. Money flag when the case talks about a payment or a limit |
| Sources | Which of the eight lamps the case is allowed to depend on |
| Approvers | Business approver. Risk and Compliance as well when the money flag is set |
| Tests | The fixed set, including the injection sentence |

The offline regular-expression parser in the HTML is a demo stand-in. Production drafting is `neev.draft`, and production execution is the structured case. The prose is not re-interpreted on the customer path.

Publish writes version 1 at 10 percent. The containment evaluator, 48 hours later, expands to 100 percent only when containment is at or above 60 percent and the complaint rate for that module is within the threshold product configured. Otherwise it pauses and opens an approval task. An approver can pause earlier from the live registry. Pause is a generation bump in Aerospike. In-flight cases finish on the version they started with. New cases stop matching.

## 3. JIRA proposals

A scheduled poll reads the projects and issue types engineering has agreed. For each issue that mentions a screen, a route, an error code, or a customer-visible phrase, the worker opens a proposal:

| Proposal contains | Proposal does not contain |
|---|---|
| Issue key, type, target release, summary | Customer names or account numbers |
| The guidance it would change | A write back to JIRA other than a comment the engineering owner has explicitly allowed |
| A draft addition, edit, or retirement of a template or a route | An automatic publish |

The prototype's three fixtures are the shapes the worker must be able to represent:

| Shape | Example fixture | Effect once approved |
|---|---|---|
| Known defect with a workaround and a notify-when-fixed | Statement download | Defect row journey 3 already uses |
| Route retired after a dated overlap | Add Payee moved, old deep link for 30 days | The route id is removed from the allow-list on the date. The host keeps the route until that date |
| FAQ retired because a feature is withdrawn | Quick Transfer | Those chunks are unpublished and their embeddings are deleted |

The approver is a product owner or a tech lead, and is not the worker. Reject leaves the current guidance in place. The decision is an audit row.

Customer-path latency does not include this poll. If JIRA is down, proposals are late and resolutions continue on the last approved generation.

## 4. Analytics

The analytics tab is the projection read model: counts by week, by module, by class, and by code, plus whether that code has a live use case and whether cases with that code became a complaint. It exists so an operator can see the prototype's question: which errors the agent already handles. It is not a log browser. A person who needs a raw log uses Drishti, under Drishti's access, with the correlation id from the ticket.

The illustrative week ending 21 November 2026 is not loaded.

## 5. Auto RCA on the investigation ticket

This is the path the brief requires: if the session cannot resolve the issue, a ticket is created, and the agent adds an RCA to that ticket.

```mermaid
sequenceDiagram
  participant O as orchestrator
  participant T as tickets
  participant Q as Pub/Sub
  participant L as learning
  participant E as evidence
  participant S as ServiceNow
  participant C as CRM

  O->>T: Decision TICKET, idempotency key
  T->>C: Safe summary, correlation id, frozen sentence
  T->>S: Incident, same key, parent fingerprint if one exists
  T-->>O: Reference for the customer sentence
  T->>Q: rca.attach
  L->>E: get_safe_rca, only if the gate still says run
  E-->>L: Safe object, or rejection
  L->>S: Sanitised RCA fields, or "RCA unavailable"
  L->>C: Short safe paragraph, same content the customer could be shown
```

| Rule | Why |
|---|---|
| The customer receives the reference inside the response budget. The RCA arrives later | 7,000 a month must not sit on the customer P95. Investigators work in minutes. Customers need the reference now. |
| One Drishti call, fail closed | The same rule as the synchronous path. A rejection still leaves the correlation id on the ticket so the investigator can open Drishti. |
| The ServiceNow fields are the safe object: class, module, code, safe narrative, fingerprint, correlation id, defect key if a known defect matches, owner hint | An investigator can route the ticket without reading a stack trace in ServiceNow. |
| The CRM paragraph is the same grade of language as the customer sentence | CRM is readable by people who talk to the customer. |
| A second attach with the same hash does not add a second story | At-least-once delivery. |
| Functional outcomes never enter this job | Journey 1, 2, 3, 4, 7, and the misroute in journey 6 do not generate investigation RCAs. Journey 5's fraud report carries the device flags and the customer's answer, not a log RCA. |
| Parent incident | A fingerprint that already has an open incident is linked. A new incident per customer is how 7,000 becomes a queue no one can read, and how an outage becomes a lakh of incidents. |
| Low confidence or high impact | The ticket is created in the HITL queue and the RCA job still runs, so the reviewer sees the safe object. The customer sentence says the case is with a person. |

The "AI agent" in this path is the same agent and the same safe-RCA tool. It does not gain a log-reading tool on the ticket path. The narrative is the template filled from the safe object. `neev.chat` is not called to write the RCA. That keeps P3, and it keeps 7,000 tickets from becoming 7,000 generative calls. If product later wants a paraphrase, it is a flagged template step under the staff budget, still forbidden-term checked, and still unable to introduce a fact that was not in the safe object.

## 6. Roles on this plane

| Action | Operator | Approver | Risk and Compliance | Auditor |
|---|---|---|---|---|
| Draft use case, rule, template, catalogue | Yes | | | |
| Publish a non-money use case | | Yes, and not their own draft | | |
| Publish a money use case | | Yes | Yes | |
| Publish a cluster at or above 60 | | Yes | When the money flag is set | |
| Classify a cluster below 60 | | Yes | | |
| Approve a JIRA proposal | | Yes | | |
| Pause a use case or a module | | Yes | | |
| Kill switch | | Yes | | Informed by the page |
| Read audit | | | | Yes |

## 7. What "reducing ServiceNow tickets" is allowed to mean

Capability 8 says same-session resolution reduces ServiceNow volume. The counters in [CN-09-Journeys.md](CN-09-Journeys.md) are how that is observed. A target percentage is not in the prototype and is not set here. The design's contribution is that a functional case, a known defect, and a misroute do not open an MB/NB incident, and that the incidents which remain carry one RCA and share a parent when they are the same fingerprint.
