# Incident Management for Retail AI

In my retail years, an incident was a spilled aisle, a till down, a customer at the desk with a receipt and a grievance. Somebody senior was called, it was fixed, and the story was told at the next managers' meeting so it would not happen twice. An AI incident has the same shape with one difference: the till does not know it is down.

## What counts as an incident

Three kinds.

1. **The decision was wrong:** A refund was blocked that should have passed, or a price moved when it should not have.
2. **The system drifted:** Outputs shifted and nobody revisited the thresholds.
3. **The oversight failed:** The queue sat unstaffed, or the reviewer signed without reading. The third kind is the quiet one, because from outside nothing looks broken.

## The first hour

Speed matters less than sequence. Four moves, in order.

1. **Stop the harm:** Pause the decision type, not the whole system, if you can identify which decision type is wrong.
2. **Tell the customer:** The person affected hears from a human, before the vendor and before the regulator, subject to any applicable legal or regulatory notification requirements.
3. **Preserve the evidence:** Secure logs, inputs, and records before anyone reconfigures the system. Restrict access where needed and maintain an evidence trail.
4. **Name the owner:** Use the accountability register in document 04 to identify the person responsible for the response.

## Blame and learning

An incident review asks two questions and must not confuse them: who was accountable, and what the system allowed. Punish the person who escalated in good faith and you will never hear from the floor again. The refund override test in document 02 set the pattern: the finding is not that the model erred, it is that authority was never connected.

## The artifact: the retail AI incident record

Use one page per incident. A blank is not evidence: mark unknown and assign an owner.

| Field | Incident record |
|---|---|
| Date and time detected | [YYYY-MM-DD, HH:MM, time zone] |
| How detected | [Customer complaint / staff report / monitoring / oversight / other] |
| Decision type | [Decision and system reference] |
| Customers affected | [Known number or scope; mark unknown if not established] |
| What was stopped and when | [Decision type, control applied, date and time] |
| Who was told and when | [Person / role, notification, date and time] |
| Root cause in one sentence | [Finding or unknown, with investigation owner] |
| What changed so it cannot repeat | [Corrective or preventive action] |
| Owner of that change | [Named person and role] |
| Date closed | [YYYY-MM-DD, or open] |

Any retailer can handle an incident. The ones worth buying from are the ones that change because of it.
