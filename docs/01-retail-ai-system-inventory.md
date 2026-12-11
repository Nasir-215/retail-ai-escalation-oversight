# The Retail AI System Inventory

Before an organization can oversee its AI, it has to know where AI already touches its decisions. In my retail years, refund and discount authority lived in a policy manual. Today that authority is split three ways: a policy, a model, and whoever knows the override screen. Most governance failures I have seen begin in the gap between those three.

## Inventory decisions, not just tools

A tool inventory tells you what you bought. A decision inventory tells you what you are responsible for. Start from the decisions, then attach the systems that touch them. The question is not "what AI do we own" but "which decisions does AI assist, and who carries authority when it does".

## What to capture

For every AI-assisted decision, assign a stable Decision ID and record:

1. The decision, in plain words, and where it happens: store, channel or back office.
2. The system or model that assists it, and the vendor if third party.
3. The decision's impact and risk rating, using criteria the retailer defines. Consider customer rights, financial exposure, safety, employment, scale and reversibility.
4. The degree of AI autonomy: information only, recommendation, decision subject to human approval, or decision made automatically.
5. The human control: who reviews, who can stop or reverse the outcome, and where that authority is technically enforced.
6. The accountable human owner, plus the deputy who provides continuity when the owner is unavailable.
7. What the log records, where it is held, how long it is retained, and the evidence reference used to trace a review or incident.
8. The last review date and next scheduled review. Review at least quarterly, and sooner after a material system, process, vendor or risk change.

## Where to look in retail

Pricing and markdowns. Promotions and personalized offers. Refunds, returns and exchange approvals. Credit and payment terms. Staffing and scheduling. Replenishment and demand forecasting. Loss prevention flagging. Customer service triage and chat.

In a 105 store operation I helped run, most of these existed in some form without anyone calling them AI. The label is new. The accountability questions are not.

## The artifact: Retail AI decision inventory register

Use one row for each decision AI assists. Give each decision type a stable Decision ID and use it consistently in the escalation, oversight, accountability and incident records. Record the actual system and authority path, not what a policy says should happen. Apply the retailer's documented risk criteria consistently. If a field cannot be completed, mark it "unknown", assign an owner and due date, and track it to closure. Do not treat a blank as evidence that no AI is involved.

| Decision ID and decision / location | System, model and vendor | Impact / risk rating | AI autonomy and human control | Accountable owner / deputy | Override route and evidence reference | Last / next review |
|---|---|---|---|---|---|---|
| Pricing and markdowns |  |  |  |  |  |  |
| Promotions and personalized offers |  |  |  |  |  |  |
| Refunds, returns and exchanges |  |  |  |  |  |  |
| Credit and payment terms |  |  |  |  |  |  |
| Staffing and scheduling |  |  |  |  |  |  |
| Replenishment and demand forecasting |  |  |  |  |  |  |
| Loss prevention flagging |  |  |  |  |  |  |
| Customer service triage and chat |  |  |  |  |  |  |

A Decision ID identifies a decision type, not an individual transaction or incident. Use a separate Case ID for each specific escalation or incident, and record evidence references that point to the relevant logs or supporting records. This inventory is the foundation for the four documents that follow: escalation, human oversight, operational accountability and incident management. An organization that cannot fill this page cannot honestly claim any of the four.
