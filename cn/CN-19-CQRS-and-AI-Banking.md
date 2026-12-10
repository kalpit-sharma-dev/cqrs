# CQR and AI Banking

CQR stays a product of its own. AI Banking is one caller of it, the same way Mobile Banking, Internet Banking, and CRM are callers. CQR is not a feature inside the AI Banking chatbot, and the chatbot is not the way every customer reaches CQR.

Two facts sit outside the concept note and are taken from the current brief. AI Banking serves top-tier customers. CQR is for every customer of the Mobile Banking app, so that failed journeys stop becoming tickets. The app can have one chat window. It cannot have two.

## The one-window rule

AI Banking owns the only chatbot. It is on the home screen for a top-tier customer, and it is the place for a conversation: what product to buy, how to open a deposit, how to start a loan.

CQR does not add a second chat. On the Mobile Banking app the customer already has open, CQR is a sheet on the screen where something failed. The sheet shows one frozen sentence and the buttons for screens the app already has. Typed text exists only on that sheet, after the customer taps Ask on that journey. It is not a thread, it is not on the home screen, and it is not a second bot.

A top-tier customer who is already inside the AI Banking chat does not get a CQR chat beside it. The AI Banking orchestrator calls CQR over A2A, receives the sentence and the buttons, and draws them inside its own window. CQR still decides the sentence. AI Banking only displays it.

| Customer | What they see | Who owns the pixels |
|---|---|---|
| Anyone in Mobile Banking, on a failed login, transfer, UPI payment, payee, card, or statement | A sheet on that screen | The Mobile Banking app, using the CQR module |
| Top-tier customer who opened the chatbot | One chat window | AI Banking |
| That same top-tier customer, when the chat turns into a failed payment or "not our product" | The same one window, now showing CQR's sentence and buttons | AI Banking draws it. CQR produced it. |
| Internet Banking | The same sheet, in the logged-in website | Internet Banking |
| Contact centre | The frozen sentence on the case | CRM |

There is no CQR icon next to the AI Banking icon.

## What each project is for

| | CQR | AI Banking |
|---|---|---|
| Job | Stop a failed journey from becoming a ticket, and stop a second debit. | Hold a conversation for a top-tier customer, and carry product journeys. |
| Who | Every Mobile Banking customer, Internet Banking, and the contact centre. | The top-tier segment. |
| When it appears | A failure, a decline, a repeated MPIN, a risky-app block, or Ask on that journey. A successful login does not open it. | When that customer chooses to talk. |
| What "done" means | The customer is back on the bank screen, or they hold one complaint reference. Count tickets that were not opened. | The conversation continues, or the product agent takes over. |
| What it will not do | Sell a mutual fund, open a deposit, originate a card, or post a payment. Those return `OUT_OF_SCOPE`. | Replace the payment gate, the cooling rule, or the grievance clock. |

A question such as "how do I buy a mutual fund?" belongs to AI Banking when the customer is in that chat. Asked from a failed transfer, CQR answers only the failure. It does not become a product advisor in order to keep the conversation.

## What must stay in CQR

These are the reasons the ticket number moves. If they move into the chatbot, they exist only for the top tier, and the rest of the base keeps opening tickets.

| Kept in CQR | Why it cannot be a chatbot feature |
|---|---|
| The payment gate | Status is read once. Pending, unknown, reversed, or a failed read means do not pay again. A model in a chat must not be the thing that decides a second debit. |
| Catalogue, live rule, and known defect | Most failures are a code or a cooling rule. They are answered in about a second and a half, with no model call. A chat that calls a model on every turn cannot sit on every failed payment. |
| One frozen sentence | The sentence is the record of what the customer was told. It does not change when the template is edited later. A chat transcript is not that record. |
| One grievance clock | One complaint, one reference. The clock does not start again. A second bot would open a second case. |
| Chips that are routes | Pay by UPI, reset MPIN, add payee. The app performs the PIN. CQR never posts the payment. |
| Paste scan | Code reads a payee paste and drops it. The model never sees the raw paste. |
| Not our product | Another bank's card, or a third-party UPI payment, does not become an MB ticket. |
| Root cause on the investigation ticket | When a ticket is unavoidable, one safe cause is attached. Raw logs stay in Drishti. |
| Maker-checker and the 10 percent rollout | A money rule is published by someone who did not write it, to a slice of customers, and it pauses if containment falls. |
| The same answer in the branch, on the web, and on the phone | Internet Banking and CRM read the same engine. A chatbot for one segment cannot be that engine. |

## What stays in AI Banking

| Kept in AI Banking | Why CQR does not take it |
|---|---|
| The one chat window for top-tier customers | The app cannot carry two. |
| Product journeys | Open a deposit, a loan, a card, buy a fund. CQR returns `OUT_OF_SCOPE` and the orchestrator continues. |
| A conversation that is not a failed journey | Advice, exploration, and a next product. CQR is not invoked for a successful login or a balance. |
| How the sentence is drawn inside that window | AI Banking renders `sentence`, the chips, and the route. It does not receive the staff trace, and it does not keep a second copy of the case. |

## How the two connect without one absorbing the other

1. Mobile Banking integrates the CQR sheet on the journey screens. That integration is with the app team, not with the AI Banking team.
2. AI Banking integrates one A2A call for a servicing failure and for "not ours." Origination stays on AI Banking's own agents.
3. CQR owns the case, the frozen sentence, the idempotency key, and the ticket. AI Banking owns the dialogue and the segment.
4. The log line is still `MBR` or `NB`. AI Banking does not create a third log estate.
5. The success number for CQR is tickets not opened, misroutes avoided, and second debits avoided, across the whole base. The success number for AI Banking is whatever that programme sets for the top tier. One number cannot be used to fold CQR in.

## Ways the overlap comes back, and how to refuse them

| Proposal that collapses the two | What to say |
|---|---|
| "Put CQR's answers inside the chatbot and drop the sheet." | The sheet is how every customer gets the answer on the screen that failed. The chatbot is a segment. Dropping the sheet drops the ticket reduction. |
| "CQR is the chatbot for everyone, AI Banking is the chatbot for the top tier." | That is two chat windows, or one chat with two owners. CQR is the sheet plus the engine. AI Banking is the only chat. |
| "AI Banking will also reduce tickets, so CQR can be a skill inside it." | Ticket reduction for the whole base needs the payment gate and the catalogue on every failed journey. A skill behind a top-tier bot does not run when an ordinary customer’s transfer fails. |
| "One model can answer both the fund question and the failed transfer." | The fund question is `OUT_OF_SCOPE` for CQR. The failed transfer is a rule and a status read. Mixing them puts a model on the debit decision. |
| "Ask on the home screen for all customers." | That becomes the second bot. Ask stays on the journey sheet. The home screen bot, where it exists, is AI Banking, and it calls CQR only when the topic is a servicing failure. |

## The line to hold

CQR is the resolution engine for the whole bank's digital servicing failures. AI Banking is a top-tier conversation product and one of four callers. They share a contract. They do not share a window, a backlog, or a success metric.
