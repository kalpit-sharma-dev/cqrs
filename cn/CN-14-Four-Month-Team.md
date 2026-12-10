# What it takes to build this in four months

Four months is enough for the staff console, the engine behind it, and a logged-in Mobile Banking trial of the journeys whose owners have answered. It is not enough to switch on every module, both customer apps at full scale, pre-login, notifications, and automatic root-cause on day one.

The volumes we are building for stay the same: 5.5 crore customers, 1.7 crore logins a day, about 7,000 investigation tickets a month. The four-month release does not serve all of those logins. A login still does not call the assistant. The trial is a small share of one channel.

## The team

Seven people, dedicated, for the four months. One designer for the first two months, then reviews only.

| People | Role | What they own |
|---|---|---|
| 1 | Lead | The build order, reviews, and the Go service that the channels call. Also codes. |
| 3 | Go engineers | The case flow, the rules and the decision, CRM and ServiceNow tickets, PostgreSQL, and Aerospike. |
| 2 | UI engineers | The staff website, and the Mobile Banking assist module. |
| 1 | QA | The safety checks: wrong customer, paste that tries to change a limit, "do not pay again", one complaint reference, kill switch. |

That is the build team. These people are also required, and they are not hired into this team:

| From the bank | Time | Why the build stops without them |
|---|---|---|
| One product owner | Throughout, a few hours a week is not enough in month one | The open questions in `CN-13-Questions-for-Owners.md` are theirs. Unanswered questions keep journeys switched off. |
| Mobile Banking app engineers | One or two, from the month the module is ready to sit inside the app | We do not ship a new app. Someone who already owns the Mobile Banking app has to place the module and pass the journey id. |
| A CRM developer | Short, when the case types are confirmed | We cannot invent a "resolved in the app" case type. |
| AppSec, and a privacy review | Review slots, not a full-time seat | The customer trial does not start without them. |
| Someone from production engineering | Part of the last month | Environments, keys, and the two-region layout. The recovery drill itself is after this release. |

Risk, Compliance, Neev, Drishti, Payments, and Fraud are the owners in the questions file. They answer. They do not sit on this team.

## The UI

We build two new surfaces. We do not redraw the bank's own screens.

| UI | New screens | Who builds it |
|---|---|---|
| Staff console | Five pages: new errors waiting for approval, the charts, write-a-use-case, the live list with pause, and settings (modules, the cooling rule, JIRA proposals, the audit log). | One UI engineer, on the bank's existing staff website pattern. |
| Assist module inside Mobile Banking | Four states: the small prompt, the answer sheet with buttons, the blocked-app sheet, and the paste preview. | One UI engineer, React Native, inside the current app. |
| Internet Banking | The same four states, in the logged-in website. | The same UI pair, only after the Mobile Banking trial is in test. If Internet Banking must launch in the same four months, add one UI engineer. |
| AI Banking | No new screen. Their app shows the sentence and the buttons we return. | No UI from this team. A short joint test at the end, if their orchestrator is ready. |
| Login, home, payments, cards, statements, MPIN, OTP | None. These screens already exist. | The channel team only connects a route. |

So the UI count for the four-month plan is **two UI engineers, and nine screens**: five for staff, four for the customer. The tenth, Internet Banking, is the same four states again and fits only if Mobile Banking is already in test.

A designer is needed for those nine screens, using the bank's type and colours. This is not a new visual identity.

## What those seven people finish

| By the end of month | In the hands of a user |
|---|---|
| 1 | Staff can sign in. Modules, the cooling rule, and answer templates can be drafted and approved by a second person. Nothing is shown to a customer. |
| 2 | Staff can turn a plain-language description into a use case, run the abuse checks, and publish it to 10 percent. CRM can send a question and get a sentence back, for the codes product has confirmed. |
| 3 | The Mobile Banking module is inside a test build: prompt, answer, buttons that open the existing screens. Paste is scanned and thrown away. |
| 4 | A small logged-in trial on Mobile Banking, for the journeys whose rules and codes have been confirmed. A complaint is raised only when we cannot resolve it, one reference, no duplicate. The cause on an investigation ticket is attached only if Drishti's safe API is actually available. |

## What does not fit in four months

- Loans, fixed deposits, and investments. They have no story in the prototype.
- Pre-login, except a written design. The risky-app journey needs the fraud team's flag names first.
- SMS and push for "your limit has ended" or "the fix is live".
- Reading every JIRA project. A hand-entered known defect is enough for the trial.
- A rollout to all 5.5 crore customers. The end of month four is a small percentage of logged-in Mobile Banking, and only if the owner answers have arrived.
- Internet Banking and AI Banking as a promise. They are the same engine. They are a following release unless a third UI engineer is added for Internet Banking.

## What moves the number

| If this is also required inside four months | Add |
|---|---|
| Internet Banking customer trial in the same release | 1 UI engineer |
| Drishti safe cause on every investigation ticket, and their API is not ready | 1 Go engineer, and only after Drishti commits a date. Otherwise the ticket still carries the journey id and a person opens Drishti. |
| The owner questions are still open at the end of month one | No extra people. The customer trial slips. More engineers do not invent the cooling limit or the grievance clock. |
