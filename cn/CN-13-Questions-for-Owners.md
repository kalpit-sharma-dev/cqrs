# Questions for the owners

These are the decisions this architecture did not make. The concept-note prototype says its names, amounts, error codes, and limits are examples and must be checked with product, risk, and compliance before anyone uses them. The earlier design left the same items with the owning teams.

Each section is written so it can be forwarded as it is. The question is the part to ask. "Until we hear back" is what engineering will do in the meantime, so a missing reply does not become a guessed rule.

Please do not treat the following as open. They are already decided, and a different answer would be a new design:

- A successful login does not call the assistant. Neither does the payment submit button.
- The assistant does not move money, set a limit, or change a card control. It opens the bank screen the customer already has, with the details filled in, and the customer confirms with the existing MPIN, OTP, or UPI PIN.
- Raw logs stay in Drishti. The ticket gets a plain-language cause, not a stack trace.
- A complaint reference is created once. Asking again returns the same reference.
- Neev is the only model, and only one service is allowed to call it.

## 1. Product, with Risk on the money questions

Ask the Mobile Banking and Internet Banking product owners. Copy Risk on questions 1 and 2, because those set a limit the customer will be offered.

### 1. What is the real new-payee cooling rule?

The prototype uses a sample: 24 hours, Rs 50,000 on the restricted transfer, Rs 1,00,000 by UPI in a day, and Rs 1,00,000 as a one-time transfer. It also says the customer should be told when the cooling period ends. The screen itself says these numbers are examples.

**Question.** For a payee who was just added, what are the real hours and the real rupee caps on IMPS, UPI, and a one-time transfer? Should the customer be notified when cooling ends? Who is allowed to change this rule later, and does Risk have to approve every change?

**Why we are asking.** The assistant will read this rule live. If we ship the sample numbers, customers will be told the wrong limit.

**Until we hear back.** The payee-cooling journey stays switched off. We will not hard-code the sample.

### 2. What window may we offer after an international card decline?

The prototype offers international online usage for 7 days, capped at Rs 20,000, switching itself off on a fixed date. Those numbers are also examples. The customer still confirms on the existing card-control screen.

**Question.** When a customer's international online usage is off and a payment has already been declined, what duration and what rupee cap may the assistant propose? Should that window turn itself off, and after how long? Is Risk's approval required before this offer is shown to any customer?

**Why we are asking.** The assistant must not invent a card limit. The chat cannot turn the control on. It can only propose numbers you have approved.

**Until we hear back.** This card journey stays switched off.

### 3. When is a rise in complaints big enough to stop a new answer?

A new answer goes to 10 percent of customers first. After 48 hours it can go to everyone, but only if most people got an answer in the session and complaints did not jump. The prototype says "60 percent resolved in the session" and "no complaints spike". It does not say what size of spike is too big.

**Question.** Compared with the normal complaint rate for that module, what increase should pause the rollout? For example, any increase, a 20 percent increase, or a number you set per module. Who watches this, and who is allowed to press pause?

**Why we are asking.** Without this number the assistant cannot safely move from a small trial to all customers.

**Until we hear back.** New answers can be drafted and approved, and they stay at 10 percent. They do not expand.

### 4. Which journeys are in the first release to customers?

The prototype shows seven stories: MPIN after a fingerprint change, a new payee blocked by cooling, a statement that will not download, a safe way to paste a payee, a risky-app warning, a PhonePe or other-bank query that should not become our ticket, and an international card decline. Loans, fixed deposits, and investments are named and have no story.

**Question.** Are those seven the right first set for logged-in Mobile Banking? Should Internet Banking get the same set? Which of them must wait? Are loans, deposits, and investments meant to stay off until you write a story for them?

**Why we are asking.** The registry can hold every module. Switching one on without a story means the assistant will guess.

**Until we hear back.** No customer module is switched on. Staff can still use the ops console.

### 5. What may the customer be told about a known bug?

For the statement failure, the prototype tells the customer that a fix is coming in a named release and offers to email the statement. Internal ticket numbers are on the staff screen.

**Question.** May the customer sentence name a release, such as "11.2", or should it only say that a fix is scheduled? Should the customer ever see an internal defect number? For the statement, is emailing it to the registered email address the workaround you want?

**Why we are asking.** The sentence, once shown, is kept as the record of what the customer was told. We need the wording from you, not from the sample screen.

**Until we hear back.** The statement journey stays off. No release name and no defect number are put in a customer sentence.

### 6. Which real error codes match these stories?

The prototype uses sample codes such as a cooling-limit code, a statement-timeout code, a session-expired-after-biometric code, and a biller-not-responding code. They are illustrations.

**Question.** For each of the seven stories, what is the real error code from Mobile Banking and from Internet Banking, and is the same code used on both? Which of those codes are a business rule, which are a known defect, and which are a failure outside the bank?

**Why we are asking.** The assistant recognises a code. It does not read the words "something went wrong" and invent a cause.

**Until we hear back.** The catalogue stays empty for those stories. An unknown code is queued for a person. It is not auto-published.

## 2. Compliance

### 7. When does the grievance clock start, and how long is it?

If the customer asks to complain, or the assistant cannot resolve the issue, a complaint is raised and a reference is given. The same complaint raised again returns the original reference. The clock does not start a second time. An explanation of a limit or a known bug does not, by itself, raise a complaint.

**Question.** How long do we have to resolve a complaint once it is raised? Which actions start that clock: the customer tapping "raise a complaint", a fraud report, a dispute on a payment that did not reverse, or anything else? Please confirm that a problem we explained in the session, with no complaint, does not start the clock.

**Why we are asking.** The due time is a compliance number. It is not in the prototype. The assistant can start the clock only once, and only for the actions you name.

**Until we hear back.** We will not show the customer a due date. We will still create a single reference when a complaint is actually raised.

## 3. CRM

### 8. Can CRM record "resolved in the app" without opening a complaint?

Several stories end with the customer helped and no ticket. The prototype still wants that outcome remembered so the same problem is recognised next time. A complaint would start the grievance clock, which is the wrong result for a solved problem.

**Question.** Does CRM have an interaction type for "resolved in the app, not a complaint"? If yes, what is it called, who can see it, and does it start any clock or any customer communication? If no, we will keep that record only inside CQR.

**Why we are asking.** Writing a normal CRM case for every solved problem would open complaints the customer did not ask for.

**Until we hear back.** Solved journeys are stored in CQR only. Nothing is sent to CRM for them.

### 9. How should a fraud report be raised?

If the app is blocked because a remote-access app is present during a call, and the customer agrees, the assistant raises a fraud report and gives the reference. This one does create a case. It is not an "app will not open" technology ticket.

**Question.** Which CRM case type should that report use? Who works it? What must we send, and what must we leave out? We will not send the other person's phone number, a list of installed apps, or any MPIN or OTP.

**Why we are asking.** The prototype shows a fraud reference. It does not name the CRM case type.

**Until we hear back.** The risky-app journey can warn the customer and open the uninstall steps. It will not create the fraud case.

### 10. What should the contact-centre agent see later?

When someone calls the next day, the agent needs to see the exact sentence the customer was shown, and the complaint reference if there was one.

**Question.** Is the frozen sentence, the time, and the reference enough for the contact-centre screen? Do you also need the staff trace (which rule fired, which sources were used), and who is allowed to see that trace?

**Why we are asking.** The customer sentence is the record. The internal trace explains the decision and should not be visible to every CRM user.

**Until we hear back.** CRM receives the sentence, the time, and the reference only.

## 4. ServiceNow and the investigation team

About 7,000 investigation tickets are raised a month. When the assistant cannot resolve an issue in the session, it raises the ticket immediately and adds a plain-language cause afterwards. The investigator uses a correlation id to open the raw logs in Drishti. The same fault for many customers becomes one parent incident, not one incident per customer.

### 11. Is that ticket good enough to investigate?

**Question.** For an investigation ticket, are these fields enough: module, error code, plain-language cause, correlation id, and the parent incident if the same fault is already open? Do you need anything else that is still safe to show outside Drishti? Please confirm you do not want stack traces, server names, or log extracts copied onto the ServiceNow ticket.

**Why we are asking.** The cause is added by the assistant from the sanitised result. If the investigation team needs a different set of fields, we need that list before the first ticket is raised.

**Until we hear back.** We will use the field list above. We will not copy raw logs onto the ticket.

## 5. Neev

The assistant calls Neev only for an unusual free-text question, and for staff drafting an answer that a person then approves. Everyday cases are answered from the catalogue and the rules. Prompts are not stored by this system.

### 12. Are prompts kept, and are they used for training?

**Question.** Does Neev store these prompts or the replies? Are they used to train or fine-tune any model? If anything is stored, for how long, in which region, and who can read it? Please confirm the chat API and the embedding API we should call, and that both stay on the private in-India endpoint.

**Why we are asking.** Customer text can be inside a prompt. The bank's outsourcing and privacy position needs this in writing from the Neev owner. We cannot infer it.

**Until we hear back.** We still do not store prompts in CQR. Customer traffic that needs a model stays off until this answer is in writing.

## 6. Engineering, for JIRA

The assistant reads development tickets in the background and proposes changes to customer guidance, such as "this screen has moved" or "this defect has a workaround". A product owner or a tech lead approves before any change is shown to a customer. JIRA is not called while the customer is waiting.

### 13. Which JIRA projects may we read?

**Question.** Which projects, and which issue types (bug, enhancement, go-to-market), should this poll read? Who is the approver for a proposed guidance change? May the poll add a comment on the JIRA issue, or should it only read?

**Why we are asking.** "Read JIRA" without a named project list would expose every engineering ticket to this system.

**Until we hear back.** The poll is off. Known defects can still be typed in by hand and approved.

## 7. Mobile Banking and Internet Banking app teams

### 14. Can the app pass a correlation id for the journey?

The id is created when the customer starts the journey, and it is already on the logs. The assistant refuses to handle a failure that arrives without it, because a later investigation cannot be joined back to those logs.

**Question.** Does Mobile Banking already create this id, and can the assist module receive it? Does Internet Banking do the same? What is the field name?

**Why we are asking.** Without this, an investigation ticket cannot point at the right logs.

**Until we hear back.** The customer module is not switched on.

### 15. Which of these screens already exist?

The assistant does not build new screens. It opens screens the app already has.

**Question.** Do these screens exist today, and what is the route name for each: reset MPIN, turn biometrics back on, pay by UPI, one-time transfer, add a payee, email or download a statement, international card control, the steps to remove a remote-access app, raise a complaint, and phone banking?

**Why we are asking.** A route that does not exist cannot be offered. The assistant is not allowed to invent a web address.

**Until we hear back.** Only the routes you confirm are added to the allow-list.

### 16. When should the app call the assistant?

The assistant should speak up on a failed login, a repeated wrong MPIN, a declined payment, a journey error, a risky-app block, or when the customer taps Ask. It should stay quiet on a normal login, on the home screen, and while a payment is being submitted.

**Question.** Can the app raise those events without ever sending the MPIN, OTP, UPI PIN, or card PIN? On the add-payee screen, does paste into the account field stay blocked, with a separate "paste safely" action that sends the text only to the scan API?

**Why we are asking.** This is the difference between helping on a failure and calling the assistant 1.7 crore times a day.

**Until we hear back.** The app integration is not started.

## 8. Fraud and the device-risk team

### 17. What flags tell us a remote-access risk is in progress?

The risky-app story depends on signals the device-risk engine already computes, such as a remote-access app with extra permissions, and a call in progress. This system will not scan the phone and will not collect a list of installed apps.

**Question.** What are the exact flag names the Mobile Banking app can pass us? Are the same flags available before login? If the flags are missing, is it acceptable to ask the customer one question: whether someone is asking them to install an app or share their screen?

**Why we are asking.** We can act on a flag you already produce. We should not build a second detector.

**Until we hear back.** The risky-app journey stays off.

## 9. Payments

### 18. What does the payment-status API tell us?

Before the assistant says "you can try again", it reads the status of the payment. It may suggest another attempt only when the money was not debited. If the payment succeeded, is pending, was reversed, or the status service is down, the customer is told not to pay again.

**Question.** What are the real status values, for UPI, IMPS, NEFT, and RTGS? Which value means "not debited"? For a UPI payment that is pending at the other bank, how long is the auto-reversal window, and is that window on the status response or a fixed rule we should read from you?

**Why we are asking.** Telling a customer to pay again while a debit is still in doubt can create a second debit.

**Until we hear back.** No payment journey is switched on.

## 10. Statements

### 19. Can we email a statement to the registered address?

When a long statement fails to download because of a known defect, the prototype offers to email it. The address must be the one already on the customer's profile. The customer does not type an address.

**Question.** Can a service call, made with the customer's own login, ask the statement system to email that statement to the registered address? Or does the customer have to finish the existing statement screen, including any OTP?

**Why we are asking.** If the service cannot accept that call, the assistant will open the existing screen instead, and will not send the email itself.

**Until we hear back.** The email action stays off. The journey, once you approve the wording, can still open the existing statement screen.

## 11. Bill-pay operations

This is needed only when the bill-pay module is switched on. The prototype's example is one biller failing, no money taken, and the alert going to bill-pay operations rather than a Mobile Banking technology ticket.

### 20. Where should a single-biller failure be sent?

**Question.** When one biller is down and the customer's money was not debited, which queue should receive the alert? What should the customer be offered: wait and retry, and after how long?

**Why we are asking.** Raising a Mobile Banking technology ticket for another party's outage sends the investigation to the wrong team.

**Until we hear back.** Bill pay stays switched off.

## 12. Drishti

### 21. Can Drishti return a safe cause, and nothing else?

For the few cases that need a root-cause look-up, and for the cause added to an investigation ticket, this system asks Drishti for one safe result: a category, the error code, a plain sentence, and whether a ticket is recommended. If Drishti cannot make that result safe, it should return nothing, and we will use a generic sentence. We will not accept a stack trace and hide it ourselves.

**Question.** Does that safe API exist, or is it still to be built? What is the response time we can rely on? Can you confirm the result will never include server names, stack traces, or SQL?

**Why we are asking.** The customer system is not allowed to read raw logs. The whole RCA path depends on this contract.

**Until we hear back.** No case calls Drishti. Investigation tickets still carry the correlation id so a person can look the logs up in Drishti directly.

## 13. Production engineering

### 22. When will the recovery drill be run?

The design target is to lose no more than 5 minutes of data and to be back within 30 minutes, across Mumbai and Delhi regions (asia-south1 and asia-south2). Those numbers are targets. They are not yet measured.

**Question.** When can a drill be run, and who signs the recorded recovery point and recovery time?

**Why we are asking.** A target that has not been drilled is not a commitment we can give the control functions.

**Until we hear back.** The two-region layout stays in the design. We will not describe the 5 minutes and 30 minutes as proven.

## 14. CISO and the Data Protection Officer

### 23. Can we leave ordinary data-read audit logs off?

Every admin change is audited. Every decision on a customer case is stored with its correlation id, for 180 days. What we do not want is a separate audit row for every database read. At this volume that log costs more than the read, and it copies customer data into another store.

**Question.** Do you accept that workload data-read audit logs stay off, with admin activity logs and the decision record staying on? For a customer's right to erasure, do you accept that we remove the direct identifiers and leave the sentence already shown to them unchanged for the retention period?

**Why we are asking.** Both points need a recorded yes from security and privacy. The prototype does not give it.

**Until we hear back.** We build with data-read audit logs off and with erasure that does not rewrite the sentence. We do not turn the customer app on until you have signed this.

## 15. Channel analytics

### 24. How many logins become a request for help?

We know there are 5.5 crore customers, 1.7 crore logins a day, and about 7,000 investigation tickets a month. We do not know how many logins lead to a failed journey, a tap on Ask, or a proactive prompt. An older note assumed 2 to 5 percent. That assumption is not in the prototype and we are not using it.

**Question.** From current Mobile Banking and Internet Banking telemetry, how many times a day does a customer hit a failure, a decline, or a help entry? What does a busy hour look like compared with the daily average?

**Why we are asking.** Investigation volume is known and is small. The help volume is what sizes the assistant. Measuring it is cheaper than building for a guess.

**Until we hear back.** The assistant is built to grow from a small base and to fall back to a fixed sentence if it is overloaded. We will not size the database or Neev for a percentage we do not have.

## How to send this back

A reply can be as short as a number, a yes, or a no. Where a question asks for a name or a code, the real value is enough. Sample values from the prototype should not be confirmed by silence.
