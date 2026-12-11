# Incident Management for Retail AI

In my retail years, an incident was a spilled aisle, a till down, a customer at the desk with a receipt and a grievance. Somebody senior was called, it was fixed, and the story was told at the next managers' meeting so it would not happen twice. An AI incident has the same shape with one difference: the till does not know it is down.

## What counts as an incident

An incident is not limited to a visibly wrong model output. It includes:

1. **Wrong or harmful decision:** a refund is blocked unfairly, a price changes unexpectedly, or a customer or employee is adversely affected.
2. **System drift or unexpected change:** outputs shift, thresholds change without approval, a model or configuration is updated unexpectedly, or performance degrades.
3. **Oversight or control failure:** the queue is unstaffed, a reviewer signs without reading, an override fails, or access controls do not work.
4. **Data or security event:** personal or commercially sensitive data is exposed, accessed without authority, lost or corrupted, or the system is subject to a suspected security compromise.
5. **Discriminatory or systemic outcome:** a pattern of disparate or otherwise unjustified outcomes appears across customers, employees, stores or groups.
6. **Vendor or service disruption:** a provider outage, integration failure or third-party change interrupts or alters a decision process.

Record suspected incidents promptly. Investigation determines cause and severity; uncertainty is not a reason to leave the event unrecorded.

## The first hour

Speed matters less than sequence. The exact actions depend on severity, but the first response should establish control.

1. **Stop or contain the harm:** pause the affected decision type, workflow, integration or access route where possible. Avoid disabling unrelated operations unnecessarily. Activate a documented manual fallback if the decision remains necessary.
2. **Protect people and communicate:** provide affected customers with an appropriate human contact and a clear update. Do not make promises before facts are established.
3. **Preserve the evidence:** secure logs, inputs, outputs, model and configuration versions, access records and relevant communications before reconfiguration. Restrict access where needed and maintain an evidence trail.
4. **Activate accountability:** use the register in document 04 to contact the accountable owner and deputy. Assign a case reference and severity, open an incident record, and involve security, privacy, legal, operations or the vendor as the incident requires.
5. **Notify through the correct routes:** notify vendors, regulators, customers and other relevant parties according to the incident's nature and applicable contractual and legal deadlines. Customer communication must not delay a mandatory notification.

## Recovery and permission to resume

Stopping the immediate harm is not the same as restoring safe operation. Before resuming an affected AI-assisted decision:

- use the manual fallback or an approved alternative while the risk remains unresolved;
- roll back the model, configuration or integration where that is the safest verified option;
- test the corrective action in a controlled environment against the failure that occurred and relevant regression cases;
- obtain documented approval from the accountable owner and any required risk, security, privacy or operational authority;
- define enhanced monitoring, sampling and a review point after restart.

If the cause is unknown or the control cannot be demonstrated, keep the affected decision route paused or under an explicitly approved restricted mode. Record who authorised resumption, the evidence considered and the conditions imposed.

## Blame and learning

An incident review asks two questions and must not confuse them: who was accountable, and what the system allowed. Punish the person who escalated in good faith and you will never hear from the floor again. The refund override test in document 02 set the pattern: the finding is not that the model erred, it is that authority was never connected.

Feed findings into the decision inventory, escalation route, oversight sample and accountability register. Record actions, owners, due dates and whether the change prevented recurrence. Review patterns across stores and decision types, not just one incident at a time.

## The artifact: the retail AI incident record

Use one page per incident. A blank is not evidence: mark unknown, assign an investigation owner and due date. Use the stable Decision ID to identify the decision type involved. Assign a unique Case ID to this incident and use that Case ID in related escalation and oversight records. Record evidence references separately; they should point to the underlying logs, outputs, communications or other supporting material.

| Field | Incident record |
|---|---|
| Case ID and severity | [Unique incident reference / critical, high or standard] |
| Date and time detected | [YYYY-MM-DD, HH:MM, time zone] |
| How detected | [Customer complaint / staff report / monitoring / oversight / vendor / other] |
| Decision ID and incident category | [Decision type / category above] |
| Customers / employees / stores affected | [Known scope; mark unknown if not established] |
| Containment and manual fallback | [What was stopped, when, and alternative used] |
| Evidence references and preservation | [Log or evidence IDs, inputs, outputs, versions, access records, secure location] |
| Who was notified and when | [Customer / vendor / internal teams / authority, deadline and time] |
| Root cause and investigation owner | [Finding or unknown; named owner and due date] |
| Corrective action and owner | [What changed; named person and due date] |
| Recovery tests and approval to resume | [Test evidence, approver, date and conditions] |
| Post-restart monitoring | [Enhanced sample, owner and review date] |
| Date closed | [YYYY-MM-DD, or open] |

Any retailer can handle an incident. The ones worth buying from are the ones that change because of it.
