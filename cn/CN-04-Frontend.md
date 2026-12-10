# Frontend architecture

The prototype has two surfaces: a phone running Mobile Banking, and a laptop running the ops console. Internet Banking and AI Banking are required by the brief and by capability 1, and they are not drawn as separate apps in the HTML. They consume the same resolution contract. They do not get a second assistant.

## 1. Surfaces

| Surface | Technology | Renders | Does not render |
|---|---|---|---|
| Mobile Banking assist | React Native module inside the existing app | Nudge sheet, assist sheet, blocked-state sheet, chips, toasts that quote the frozen sentence | The reasoning panel. Internal codes. A free URL. |
| Internet Banking assist | Web panel. The interaction state machine is shared TypeScript with the React Native module | The same states, in the logged-in web shell | A second login. A copy of the ops console. |
| AI Banking | No CQR screen. The bank orchestrator renders the resolution object in its own UI | Sentence, chips, route ids it already knows how to open | A CQR-owned chat transcript. |
| Ops console | Web application for staff | The five tabs in the prototype | Customer step-up, MPIN, OTP, or a payment. |
| CRM | Existing CRM UI | The staff sentence and, later, the frozen customer sentence | A second ops console. |

React Native is the customer client for Mobile Banking because that is the app the prototype simulates and the brief names. The ops console stays a web application because the prototype built it as a desktop page with tables, charts, and an audit log. Putting that page inside the customer binary would ship the staff trace to every device.

## 2. React Native module

The module is a library in the Mobile Banking app. It is not a separate application, not a separate listing, and not a WebView of the prototype HTML.

```text
cqr-assist/
  src/state/        sheet state machine
  src/api/          one client for the contract in CN-11
  src/screens/      nudge, sheet, blocked, chips
  src/handoff/      route-id to the screen the host app already has
  src/safety/       paste capture, screenshot block on credential screens
  src/i18n/         locale comes from the host app
```

The host app owns navigation, the session, biometrics, MPIN, OTP, UPI PIN, and the design system. The module receives a session handle and a route executor. It returns a route request. The host executes the route with its own step-up.

### 2.1 When the host calls the module

| Host moment | Call |
|---|---|
| Successful login, splash, balance, payment submit, card authorisation | None |
| App became active and a banner generation might have changed | `GET` banner. Cacheable. No body that identifies a transaction. |
| Login screen: biometric failed, or MPIN failed | Event `LOGIN_FAILURE` with the attempt count the host already has. The module does not read the MPIN. |
| A journey returned an error code | Event `JOURNEY_ERROR` with module, code, correlation id, screen id. |
| A payment or card control came back declined | Event `DECLINE` with the host's reference. |
| Device-risk flags at launch include a remote-access indication, including before login | Event `DEVICE_BLOCK` with the flags. No installed-app inventory is sent. |
| Customer taps Ask | `Ask` with optional typed text, length-capped. |
| Customer taps a chip | Either a local route handoff, or a command the contract allows. |

The host generates the correlation id when the journey starts and passes it through. A missing correlation id is not given a client-generated substitute that the back end will trust for RCA. The API rejects the resolve, and the module shows the host's own safe string and the complaint route.

### 2.2 Sheet state machine

```text
idle
  -> bannerOnly          a banner is on, no case
  -> nudge               proactive, one primary and one dismiss
  -> sheet               sentence, chips, optional typed Ask
  -> handoff             host is on the bank screen the route named
  -> holding             the case is async; show the reference if it exists
  -> closed
```

Rules the machine enforces on the device:

- One proactive nudge per session per use case. Dismiss is remembered for the session.
- Chips are the action ids in the response. The client does not invent a chip.
- The input on a proactive nudge is not a general chat. Typed Ask exists on the sheet the customer opened.
- Credential screens of the host (MPIN, OTP, UPI PIN, card PIN) are not overlaid with a text field that could capture the secret. The module registers no key logger and no screenshot of those screens.
- The module stores no paste, no account number, and no sentence cache that survives logout. The last case id may be held in memory for the session so a duplicate tap returns the same case.

### 2.3 Paste

Journey 4 is the only paste flow. The host's account-number field keeps its paste block. The module offers the scan action. The customer pastes into the module's scan field. The client sends the paste on the scan API over the existing TLS session and clears the field. The client log and any crash reporter attached to the module are configured to drop that field. The response is either a masked preview the customer can accept or a rejection. Accept calls the action API, which returns the three validated fields to the host, including the account number, once. The module sets those fields on the add-payee screen and does not keep them. The customer then completes the host's own OTP.

### 2.4 Deep link

A handoff payload is `{ routeId, prefill, caseId }`. `routeId` is from the host's route table (`RESET_MPIN`, `PAY_UPI`, `PAY_ONE_TIME`, `ADD_PAYEE`, `CARD_INTERNATIONAL`, `UNINSTALL_GUIDE`, `COMPLAINT`). Unknown route ids are ignored and the sheet stays on the sentence. Prefill keys that are not in the schema for that route are dropped by the host. The module does not build a URL.

### 2.5 Accessibility and locale

Text is real text, using the host's type scale. The sheet works with the host's screen reader labels. English and Hindi ship as approved templates before either locale is switched on for a module. A missing translation falls back to the approved English template. A template key is never shown.

### 2.6 Offline and failure

If the API is unreachable or slower than the host budget, the module shows the host's safe string and the complaint route. It does not retry in a loop. A banner read may use the last banner cached for a few minutes. A resolution is not cached on the device as a reusable answer for a different journey.

## 3. Internet Banking panel

The same state machine runs in the logged-in web shell. The web shell executes route ids against Internet Banking screens. Paste follows the same scan API. The panel is not served to an anonymous session except the later pre-login drop, and then only for `login` and `security`.

Content security policy on the page does not allow the panel to load a script from outside the bank origin. The panel does not embed the prototype HTML.

## 4. AI Banking

The bank orchestrator calls A2A with the same resolution request the REST contract carries. It renders `sentence`, `chips`, and `routeId` in the AI Banking UI. It does not receive the staff trace. An `OUT_OF_SCOPE` result is the orchestrator's signal to route FD, RD, loan, or origination to the agent that already owns that product. CQR does not call those agents.

## 5. Ops console

A staff web application. The bank IdP is the login. CQR does not add an IdP.

| Tab | Maps to the prototype | Writes |
|---|---|---|
| Error intelligence | Clusters, class, draft, confidence, approve, reject, make live | Approver publishes. Below 60, publish stays disabled. |
| Analytics | Class mix, module mix, top codes, whether a code already has a live use case | None. Read model. |
| Use-case builder | Plain-language draft, structured case, test conversations, approvers | Operator drafts. Two approvers on a money case: the business approver and Risk and Compliance. |
| Live registry | Source, module, trigger, approver, rollout, pause | Approver pauses. Pause takes effect on the next read of the Aerospike generation. |
| Config | JIRA proposals, module switches, workflow rule, audit | Approver. The person who edited the rule does not approve it. Auditor is read-only. |

The console shows the staff trace for a case the operator is entitled to. Account numbers are masked. Paste content is not available to reconstruct. The audit stream is append-only and is the same stream the security review samples.

Charts read aggregated counts. They do not issue a query against raw logs. The prototype's week of 21 November 2026 is sample data and is not seeded into production.

## 6. What the customer never sees

| Prototype element | Customer app |
|---|---|
| Reasoning panel, source lamps, capability numbers | Staff console only |
| JIRA keys, release names, similarity percentages | Staff console and the internal ticket. The customer sentence for a known defect says a fix is scheduled and offers the workaround, without an internal key, unless product approves a customer-safe release phrase in the template |
| Error-class tags `functional` / `technical` / `external` | Not as labels. The sentence carries the meaning |
| "Today versus with the agent" comparison | Not a screen |
| Ops metrics | Not a screen |

## 7. Host-app obligations

These sit in Mobile Banking and Internet Banking, which this repository does not build. The assist module cannot meet the journeys without them.

| Obligation | Journeys that need it |
|---|---|
| Pass the correlation id the journey already has | All |
| Emit failure, decline, and MPIN-attempt events without the secret | 1, 2, 7 |
| Emit device-risk flags the edge already computed | 5 |
| Keep paste blocked on the account field, and accept a field set from the scan result | 4 |
| Execute the route ids and run the existing step-up | 1, 2, 4, 5, 7 |
| Do not call the module on login success or on payment submit | All |
| Apply the design system, the type scale, and the screen-reader labels | All |
