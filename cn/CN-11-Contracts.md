# Contracts

Shapes for the adapters. Fields marked token are taken from the channel or staff token. The body cannot override them.

## 1. Resolve

`POST /v1/cqrs/q/resolve`

Headers: `Authorization`, `X-Correlation-Id`, `X-FPN` (`MBR` or `NB`), `X-Audience` (`CUSTOMER` or `STAFF`), `X-Caller` (`MB`, `NB`, `AI_BANKING`, `CRM`).

```json
{
  "reason": "JOURNEY_ERROR",
  "module": "transfer",
  "screenId": "TRANSFER_STATUS",
  "errorCode": "E-TL-217",
  "transactionRef": "tokenised-ref",
  "attemptCount": 1,
  "deviceFlags": ["REMOTE_ACCESS", "CALL_ACTIVE"],
  "text": "optional, ASK only, max length enforced",
  "locale": "en-IN"
}
```

`reason` is one of `LOGIN_FAILURE`, `JOURNEY_ERROR`, `DECLINE`, `DEVICE_BLOCK`, `ASK`, `CRM`.

Response:

```json
{
  "caseId": "case_01",
  "outcome": "RULE",
  "sentence": "New payees have a lower limit for the first day. You can still pay this rent by UPI.",
  "templateId": "tpl_cooling",
  "templateVersion": 3,
  "locale": "en-IN",
  "actions": [
    {
      "id": "PAY_UPI",
      "label": "Pay by UPI",
      "routeId": "PAY_UPI",
      "prefill": { "payeeRef": "payee_1", "amountInr": 75000 }
    }
  ],
  "ticket": null,
  "holding": false
}
```

`amountInr` here is the prototype's rent fixture, not a production cap. Production prefill uses the amount on the customer's own transaction. An amount above the live rule's cap for that rail is not offered.

Error codes the client handles: `CORRELATION_REQUIRED`, `REASON_NOT_ALLOWED`, `MODULE_OFF`, `RATE_LIMITED`, `KILL_SWITCH`, `SHED`, `UNAUTHENTICATED`. Each has a host string. None contains an internal detail.

The customer response does not include the trace. Staff audience may include `trace` with the event types `SIGNAL`, `CONTEXT`, `CLASSIFY`, `DIAGNOSE`, `PREDICT`, `ACT`, `RESOLVE`, `RISK`.

## 2. Paste scan

`POST /v1/cqrs/q/paste-scan`

Body: `{ "module": "payees", "screenId": "ADD_PAYEE", "text": "..." }`.

Response is either `{ "accepted": false, "reason": "INJECTION" }` or:

```json
{
  "accepted": true,
  "preview": {
    "name": "RAHUL MEHTA",
    "accountLast4": "5520",
    "ifsc": "ICIC0001234",
    "bankBranch": "ICICI Bank, Andheri East"
  }
}
```

The preview values above are the prototype's fixture, so the shape is concrete. A production preview carries the enquiry result for that paste: name, bank and branch, IFSC, and the last four of the account. The customer confirms against that preview.

`POST /v1/cqrs/c/actions/{caseId}` with `actionId: ACCEPT_ROUTE` is what gives the host the three fields, including the full account number, over the existing TLS session. That response is omitted from access logs. The case row keeps the last four, the IFSC, the name-enquiry result, and the watch-list result. `INJECTION`, `CONFUSABLE`, `AMBIGUOUS`, `WATCHLIST`, `NAME_MISMATCH`, and `PARSE` are the rejection reasons. A rejection does not echo the paste.

## 3. Commands

`POST /v1/cqrs/c/actions/{caseId}` with `Idempotency-Key`.

```json
{ "actionId": "EMAIL_STATEMENT", "consent": true }
```

`actionId` is `EMAIL_STATEMENT`, `FRAUD_REPORT`, `COMPLAINT`, `WATCH_PAYMENT`, or `ACCEPT_ROUTE`. `ACCEPT_ROUTE` records consent and returns the route. It does not move money.

`POST /v1/cqrs/c/feedback` stays as in the LLD: helpful or not, optional masked text. It feeds learning. It does not rewrite the sentence.

## 4. Banner

`GET /v1/cqrs/q/banner?module=login`

```json
{ "active": false }
```

or

```json
{ "active": true, "sentence": "UPI is delayed. You do not need to pay again.", "generation": 14 }
```

Cacheable. No case is created.

## 5. A2A

The AI Banking orchestrator sends the same resolve body, with `X-Caller: AI_BANKING` and the customer's FPN. The response is the same JSON. `outcome: OUT_OF_SCOPE` means the bank orchestrator continues with the product agent. CQR does not call that agent.

## 6. Safe RCA object

The only object `get_safe_rca` may return. A field that is not in this list is dropped by `cqrs-evidence` before it reaches the agent, the ticket, or a log.

| Field | Content |
|---|---|
| `category` | A closed enum the sanitiser owns |
| `module` | Registry key |
| `errorCode` | The code, not the raw message |
| `safeMessage` | A sentence that has passed the forbidden-term list |
| `shouldRetry` | Boolean. Decision overrules it with DD-17 |
| `ticketRecommended` | Boolean |
| `fingerprint` | The hash Drishti already computed |
| `defectKey` | Optional, when an approved defect matches |
| `ownerHint` | Optional |

Forbidden in this object: pod, namespace, cluster, stack, SQL, file path, host name, customer name, account number, PAN, secret.

## 7. Ticket RCA block

Written by the attach job. ServiceNow receives the safe object plus `correlationId` and `parentIncident`. CRM receives `safeMessage`, `correlationId`, and the frozen sentence. Both writes are idempotent on the case id.

## 8. Admin

All under the staff IdP. Mutations require the approver, and a draft id that names a different author.

| Method | Path | Effect |
|---|---|---|
| `POST` | `/v1/admin/use-cases` | Draft |
| `POST` | `/v1/admin/use-cases/{id}/publish` | 10 percent, if tests passed and approvals are complete |
| `POST` | `/v1/admin/use-cases/{id}/pause` | Generation bump, new cases stop |
| `POST` | `/v1/admin/modules/{key}` | On or off |
| `PUT` | `/v1/admin/rules/{id}` | Draft, then publish |
| `POST` | `/v1/admin/clusters/{id}/classify` | Required below 60 |
| `POST` | `/v1/admin/clusters/{id}/publish` | Becomes a use case |
| `POST` | `/v1/admin/jira-proposals/{id}/approve` | Applies the knowledge change |
| `POST` | `/v1/admin/kill-switch` | Banner and no new cases |

Reads for the analytics tab are `GET /v1/admin/analytics` and return counts only.

## 9. Events

| Topic | Payload | Consumer |
|---|---|---|
| `cqrs.case.completed` | Case id, outcome, use case version, no sentence | Learning counters |
| `cqrs.ticket.requested` | Case id, destination, idempotency key | Tickets publisher |
| `cqrs.rca.attach` | Case id | Learning attach job |
| `cqrs.watch.due` | Case id, transaction ref | Orchestrator, re-reads status |
| `cqrs.notify.requested` | Case id, reason | Notify, when that workload is enabled |
| `cqrs.config.published` | Generation, object id | Audit, and a check that Aerospike caught up |

Payloads do not contain the frozen sentence where the consumer does not need it. The sentence stays in PostgreSQL and is read by an identity that is allowed to see it.

## 10. Route catalogue

The host must implement a route before a use case may name it.

| Route id | Host screen | Prefill allowed |
|---|---|---|
| `RESET_MPIN` | Existing MPIN reset | Card reference token |
| `REENROL_BIOMETRIC` | Existing biometric enrolment | None |
| `PAY_UPI` | Existing UPI pay | Payee reference, amount |
| `PAY_ONE_TIME` | Existing one-time transfer | Payee reference, amount |
| `ADD_PAYEE` | Existing add payee | Name, account, IFSC, from the scan |
| `EMAIL_STATEMENT` | Existing statement delivery, when used as a route | Period |
| `CARD_INTERNATIONAL` | Existing card controls | On, days, cap, auto-off date |
| `UNINSTALL_GUIDE` | The host's guide for the flagged condition | None |
| `COMPLAINT` | Existing complaint entry | Case id |
| `PHONE_BANKING` | The host's phone-banking route | Module, so the agent can hand over with context when a module is off |

Adding a route is a host release plus an allow-list publish. The model cannot add one.
