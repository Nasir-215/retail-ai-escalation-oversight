# The Retail AI Escalation Protocol

In my retail years, escalation was a phone call. A store manager rang head office, a supervisor signed the refund, done. When a model assists the decision, escalation stops being a phone call and becomes something somebody designed, and whoever designed it may be long gone by the time it matters.

## Three roads up

A decision can leave the machine three ways.

1. The system escalates on its own thresholds: amount, risk score, anomaly flags.
2. The human escalates on judgment: this looks wrong and I cannot say why.
3. The customer forces it: complaint, appeal, chargeback, regulator.

Most retailers design only the first. The second gets treated as weakness, the third as somebody else's department. All three land on people, and if nobody owns them, the queue just grows.

## The authority matrix

For every escalated decision, answer five questions.

1. What triggers escalation, and how is its severity assessed?
2. Who responds first, by name or role, and who is the designated deputy?
3. Who can override, pause or reverse the decision, and at what level?
4. How quickly must the issue be acknowledged, acted on and communicated to the customer?
5. What decision, intervention and evidence reference must be recorded?

The accountable owner remains answerable for the decision. A deputy provides continuity when that owner is unavailable; the deputy's delegated authority and limits must be explicit.

## Severity and response targets

The following are starting points for a retailer to calibrate, not universal legal deadlines. Set stricter targets where customer impact, trading conditions, contractual commitments or law require them.

- **Critical:** ongoing or imminent material customer harm, significant financial exposure, safety concern, suspected security compromise or a potentially reportable incident. Acknowledge immediately through the designated route, contain or decide on containment within one hour, and provide affected customers with an appropriate update as soon as practicable.
- **High:** material decision errors or repeated failures with a meaningful customer or operational impact, but no immediate threat requiring the critical route. Acknowledge within one business hour and assign an action owner and response plan within four business hours.
- **Standard:** isolated, lower-impact challenge or exception. Acknowledge within one business day and assign a resolution target appropriate to the decision and customer commitment.

If the first responder does not acknowledge within the target, route automatically to the named deputy, then to the accountable owner or designated senior duty manager. A queue without a staffed fallback is not an escalation route. Record the actual response times and any missed target.

## The refund override test

Here is a test I propose, drawn from the refund desks I used to oversee. The core idea is not mine: it came from a public comment by Tim Zlomke on a Kevin Fumai post, and I have adapted it to retail.

Take a small batch of AI-assisted refund approvals in a test window. For half, have the authorized human withdraw approval before settlement. Then check the recipient's ledger: zero refunds should settle, even after retries. For the other half, leave approval intact: exactly one refund settles, once, no duplicates.

The test documents three things: who can withdraw approval, where the system enforces it, and what the records prove. If a withdrawn refund still settles, no policy document will save you. The finding is not that the model erred. It is that authority was never really connected.

Run this as a controlled test using test transactions or an approved non-customer-impacting environment. Confirm the payment provider's settlement and retry behaviour, define the expected outcomes before execution, and retain the test evidence. Do not create real customer refunds or reversals without the retailer's approved finance and payment controls.

## Escalation to nowhere

Two failure modes I have seen in real operations. Escalation to nowhere: the queue nobody staffs, deadlines that quietly stretch. And the rubber stamp: approval given without time to examine, which is oversight in name only. Both are workload problems dressed as governance problems, and workload always wins.

## The artifact: Retail AI escalation and override matrix

Complete one row for each Decision ID in the inventory. The accountable owner remains responsible for the decision; identify the first responder and deputy for each route. Set response deadlines that reflect customer impact, store trading conditions, legal obligations and available staffing. Identify a deputy and a route that works outside normal office hours where needed. For each actual escalation, create a unique Case ID and link it to the relevant Decision ID. Record evidence references separately so the case can be traced across the inventory, oversight and incident records.

| Decision ID / trigger | Severity | Accountable owner | First responder / deputy | Override authority and fallback route | Acknowledgement / action target | Customer update / evidence reference |
|---|---|---|---|---|---|
| Refund approval withdrawn before settlement |  |  |  |  |  |
| Refund refused or restricted by AI recommendation |  |  |  |  |  |
| Pricing or markdown recommendation challenged |  |  |  |  |  |
| Staffing or scheduling recommendation challenged |  |  |  |  |  |
| Replenishment or demand forecast exception |  |  |  |  |  |
| Loss-prevention flag disputed |  |  |  |  |  |
| Customer service triage or automated response disputed |  |  |  |  |  |
| Customer complaint, appeal or chargeback |  |  |  |  |  |

For each row, test whether the escalation route is staffed, whether the authorized person can actually change or stop the outcome, and whether the system records the intervention. If a row in the inventory has no matching row here, the machine may be deciding alone.
