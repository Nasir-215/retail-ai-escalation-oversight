# The Retail AI Escalation Protocol

In my retail years, escalation was a phone call. A store manager rang head office, a supervisor signed the refund, done. When a model assists the decision, escalation stops being a phone call and becomes something somebody designed, and whoever designed it may be long gone by the time it matters.

## Three roads up

A decision can leave the machine three ways.

1. The system escalates on its own thresholds: amount, risk score, anomaly flags.
2. The human escalates on judgment: this looks wrong and I cannot say why.
3. The customer forces it: complaint, appeal, chargeback, regulator.

Most retailers design only the first. The second gets treated as weakness, the third as somebody else's department. All three land on people, and if nobody owns them, the queue just grows.

## The authority matrix

For every escalated decision, five questions.

1. What triggers escalation.
2. Who responds first, by name or role.
3. Who can override, and at what level of the decision.
4. How fast a response is owed, to the customer too, not just the ledger.
5. What the record must show afterwards.

## The refund override test

Here is a test I propose, drawn from the refund desks I used to oversee. The core idea is not mine: it came from a public comment by Tim Zlomke on a Kevin Fumai post, and I have adapted it to retail.

Take a small batch of AI-assisted refund approvals in a test window. For half, have the authorized human withdraw approval before settlement. Then check the recipient's ledger: zero refunds should settle, even after retries. For the other half, leave approval intact: exactly one refund settles, once, no duplicates.

The test documents three things: who can withdraw approval, where the system enforces it, and what the records prove. If a withdrawn refund still settles, no policy document will save you. The finding is not that the model erred. It is that authority was never really connected.

Run this as a controlled test using test transactions or an approved non-customer-impacting environment. Confirm the payment provider's settlement and retry behaviour, define the expected outcomes before execution, and retain the test evidence. Do not create real customer refunds or reversals without the retailer's approved finance and payment controls.

## Escalation to nowhere

Two failure modes I have seen in real operations. Escalation to nowhere: the queue nobody staffs, deadlines that quietly stretch. And the rubber stamp: approval given without time to examine, which is oversight in name only. Both are workload problems dressed as governance problems, and workload always wins.

## The artifact: Retail AI escalation and override matrix

Complete one row for each decision in the inventory. Set response deadlines that reflect customer impact, store trading conditions, legal obligations and available staffing. A deadline without a named, staffed responder is not an operational control.

| Decision / trigger | First responder (role) | Override authority and level | Response deadline (including customer update) | Required record and location |
|---|---|---|---|---|
| Refund approval withdrawn before settlement |  |  |  |  |
| Refund refused or restricted by AI recommendation |  |  |  |  |
| Pricing or markdown recommendation challenged |  |  |  |  |
| Staffing or scheduling recommendation challenged |  |  |  |  |
| Replenishment or demand forecast exception |  |  |  |  |
| Loss-prevention flag disputed |  |  |  |  |
| Customer service triage or automated response disputed |  |  |  |  |
| Customer complaint, appeal or chargeback |  |  |  |  |

For each row, test whether the escalation route is staffed, whether the authorised person can actually change or stop the outcome, and whether the system records the intervention. If a row in the inventory has no matching row here, the machine may be deciding alone.
