# Journey specifications

Each journey is taken from the prototype script. The production column is the buildable reading under CN-D04, CN-D06, CN-D09, and CN-D10. Fixtures (personas, rupees, release names, JIRA keys, volumes) stay fixtures. The rule values are whatever the approved `new_payee_cooling` row contains when the journey runs.

Common preamble for every journey:

1. The channel sends an allowed reason, the FPN, the correlation id, and the token.
2. The module is on, and the use case is published to this customer's cohort. Otherwise the channel keeps its own error string.
3. Dedup: the same correlation id and the same code return the frozen sentence.
4. The customer sees the sentence and the chips. The staff trace records the lamps. The customer does not see the lamps.
5. `tickets: 0` in the prototype means no grievance and no ServiceNow incident.

## 01 — Login, biometric set changed, MPIN failing

| | |
|---|---|
| Prototype id | `login`. Module `login`. Can start in a pre-login session. |
| Sense | Face or fingerprint fails. The app falls back to MPIN. The attempt count rises. The channel says the biometric enrolment changed. |
| Understand | Catalogue and device flag. The trace in the prototype says a stored biometric key is invalid after the enrolment change, so further biometric attempts will fail, and one more wrong MPIN risks a lock. |
| Act | A nudge before the next attempt. Primary chip opens `RESET_MPIN` with the debit-card selector pre-selected from the customer's own card reference. The customer enters OTP and the new MPIN on the host screen. A second chip opens the host's biometric re-enrolment after the reset has succeeded. |
| Learn | Self-resolved record. No grievance. |
| Outcome | `GUIDED_ACTION`. |
| Sources | `device`, `behav`, `patterns`, `crm` for the self-resolved write if that interaction type exists. |
| PII | No MPIN, no OTP, no biometric template. The card reference is the token the reset screen already uses. |
| Not done | CQR does not set the MPIN. CQR does not unlock an account that the channel has already locked. If the channel reports a lock, the sentence tells the customer the official recovery route. |

## 02 — Transfer declined because the payee is new

| | |
|---|---|
| Prototype id | `transfer`. Module `transfer`. Logged-in. |
| Sense | The journey error is the generic failure string. The code on the trace is the cooling-limit code (fixture `E-TL-217`). |
| Understand | The live workflow rule, the payee's age from the payee service, the payment status, and the balance fact the template needs. The prototype's point is that this is a policy limit and not a technical failure, so a ServiceNow ticket tagged as a technology incident would be the wrong outcome. |
| Act | The sentence states the cooling rule in the approved wording, using the hours and the caps from the live rule. Chips: `PAY_UPI` and `PAY_ONE_TIME`, prefilled with the payee of the failed transfer and the amount of that transfer, and only when that amount is within the cap the rule allows for that rail. The customer enters the UPI PIN or the one-time-transfer step-up on the host screen. If the rule says notify when cooling ends, a `cqrs-notify` item is scheduled. |
| Payment gate | Status is read before any chip is returned. If the original attempt is pending, unknown, reversed, or the status read fails, the outcome is `DO_NOT_RETRY` and the alternative-rail chips are not shown. |
| Learn | Self-resolved. The mis-tag is counted as a prevented technology ticket. |
| Outcome | `RULE`, with action chips. |
| Sources | `profile`, `faq` (the rule), `logs` only as the safe code already on the event. No Drishti call. |
| Not done | The agent does not submit either payment. The agent does not raise the cap. |

## 03 — Statement download, known defect

| | |
|---|---|
| Prototype id | `statement`. Module `statements`. Logged-in. |
| Sense | Statement download fails. The code matches an approved defect (fixture `STM-504`, fixture key `MBK-4812`, a timeout when the period is long). |
| Understand | The approved defect row: affected versions, the workaround, the release that carries the fix, the customer-safe sentence. The prototype also shows an e-statement path that is not affected by the defect. |
| Act | The sentence admits the known issue, says a fix is scheduled, and offers `EMAIL_STATEMENT` for the same period. Email goes to the registered address. If the statement service requires step-up, the chip is a route to that screen instead of a server-side send. A notice is scheduled for when the defect row is marked fixed. |
| Learn | The case is linked to the defect id on the internal trace so a duplicate technology ticket is not opened. |
| Outcome | `KNOWN`. |
| Sources | `jira` via the approved defect row, not a live JIRA call. `profile` for the registered-email entitlement. |
| Not done | The customer sentence does not contain a stack trace or an internal service name. The JIRA key appears on the staff trace and on the defect row. It appears in the customer sentence only if the approved template includes a customer-safe release phrase. |

## 04 — Add payee, paste is blocked, the agent scans

| | |
|---|---|
| Prototype id | `payee`. Module `payees`. Logged-in. |
| Sense | The account field blocks paste. In-app behaviour shows the customer leaving and returning, consistent with copying a payee from another app. The prototype treats that pattern as the moment to offer a scan. |
| Understand | The scan in `cqrs-api`. Then name enquiry and the mule watch-list. The prototype's worked example is an IFSC that resolves, a name that matches, and a clear watch-list. |
| Act | The sheet shows the three fields and asks the customer to confirm. Accept hands `ADD_PAYEE` to the host with those fields. The host's OTP still runs. Reject, or a failed scan, leaves the form empty. |
| Learn | A rejected scan is a security event with no payload. A completed add is self-resolved. |
| Outcome | `GUIDED_ACTION`. |
| Sources | `behav` for the offer. `profile` and the enquiry services for the check. `patterns` if this screen has an approved use case. |
| PII | Raw paste is dropped. Logs carry the last four of the account and the result codes of the checks. |
| Not done | Neev is not called to "read" the paste. The scan cannot be overridden by text inside the paste. |

## 05 — Risky app and an active call

| | |
|---|---|
| Prototype id | `risky`. Module `security`. Tags include non-logged-in and logged-in. |
| Sense | Device-risk flags: a remote-access pattern and an active call. The prototype names a remote-access application and an accessibility grant as the fixture. |
| Understand | The combination matches the approved fraud pattern: a banking session, or a banking launch, during a remote-access indication and a call. |
| Act | The blocked sheet asks one question: whether someone is asking the customer to install an application or share the screen. The sentence states that the bank does not ask for that. Chips: `UNINSTALL_GUIDE` for the route the host can open, and a fraud report the customer accepts. After the host reports the flags clear, the sheet tells the customer they can continue, and quotes the fraud reference. |
| Learn | The fraud report is a real ticket (`tickets: 1` in the prototype). It is a fraud interaction, not an "app will not open" technology incident. |
| Outcome | `GUIDED_ACTION` plus a fraud ticket. |
| Sources | `device`, `patterns`, `crm` for the fraud case. |
| Pre-login | Allowed. No profile and no holding is read. If the flags are absent, the safety question is still asked when the host has opened the blocked screen for this reason. CQR does not scan the device itself. |
| Not done | CQR does not uninstall software. CQR does not place a call. The far-party number is not stored. |

## 06 — Not our ticket: a pending third-party payment, then another bank's card

| | |
|---|---|
| Prototype id | `notus`. Module `upi`. Logged-in. Two queries in one session. |
| Query A sense | The customer paid a merchant through a third-party UPI application. The merchant says the money did not arrive. The debit is on the customer's account. |
| Query A understand | Status is pending or deemed. The owner hint is UPI operations, not the Mobile Banking application queue. The scheme window for auto-reversal is on the status response. |
| Query A act | `DO_NOT_RETRY`. The sentence says the payment is with the beneficiary bank, quotes the customer's reference, and says the money is not to be sent again. The customer may accept a watch. The watch opens a dispute only if, after the scheme window, status is still not reversed. Accepting the watch is the consent. |
| Query B sense | A charge on a card issued by another bank. |
| Query B understand | `NOT_OURS`, owner hint `OTHER_BANK`. |
| Query B act | The sentence tells the customer to use that issuer's channel. No ticket. |
| Learn | The prototype counts two prevented misroutes and zero MB/NB tickets. |
| Sources | `logs` as the status read, `faq` for the scheme window, `profile` to see that the card is not this bank's product, `crm` only if the later dispute is created. |
| Not done | No ServiceNow incident in the MB/NB bucket. No dispute before the window unless the customer explicitly raises a complaint, which is the separate complaint command. |

## 07 — Card declined yesterday, offer a bounded window at the next login

| | |
|---|---|
| Prototype id | `card`. Module `cards`. Logged-in. |
| Sense | A decline of international online usage is on the customer's recent card events, and the customer has not retried. The prototype fires the nudge at the next login, which is a proactive event, not a call on every login. The host emits it because a stored decline is still unacknowledged. |
| Understand | The decline reason from the card system (fixture: international online is off). Behaviour: first international attempt in a long time, so the safer offer is a short window with a cap, not an always-on change. |
| Act | The sheet offers `CARD_INTERNATIONAL` with prefill: on, a duration, a cap, and an auto-off date. Those numbers come from the approved use case, not from the model. The host opens card controls and runs its own step-up. The toast in the prototype that says the switch was turned on from the chat is, in production, the host confirming that the step-up succeeded. |
| Learn | Self-resolved. No call, no ticket. |
| Outcome | `GUIDED_ACTION`. |
| Sources | `logs` as the decline record from the card system, `behav`, `profile`. |
| Not done | The chat does not toggle the control. A use case that asked the agent to set the limit without the host step-up is not approvable. |

## Coverage of modules that have no script

| Module | State until a use case is approved |
|---|---|
| `bills` | Off for the phone, even though a cluster fixture exists. The cluster can be approved as a use case without inventing a journey the HTML does not contain. The fixture behaviour is: one biller, no debit, route the alert to BBPS operations, offer a retry later, no MB ServiceNow ticket. |
| `profile` | Off. The unclassified `PRF-NULL` fixture stays in the human queue. It is not auto-published. |
| `loans`, `deposits`, `invest` | Registered, off. Capability 1 names them so the registry is complete. No journey is invented for them here. |
| Registration | Named in capability 7. No script. A registration action waits for a use case and a host route. |

## Outcome counters

The ops strip in the prototype is the definition of the counters the learning plane stores per use case, per day:

| Counter | Meaning |
|---|---|
| Resolved in session | `done.resolved` and no complaint. |
| Tickets | Grievance, fraud report, or investigation ticket. A self-resolved CRM interaction is not this counter. |
| Misroutes avoided | `NOT_OURS` where an MB/NB incident was the likely wrong path. |
| Actions | A chip the customer accepted, or a command that was sent. |
| Containment | Resolved in session, divided by cases in the cohort, for the 48-hour decision. |
