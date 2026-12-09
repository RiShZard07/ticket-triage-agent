# Evaluation report

Model: `claude:claude-sonnet-4-6`

| Metric | Value |
|---|---|
| ticket_count | 40 |
| team_accuracy | 0.85 |
| priority_exact_accuracy | 0.575 |
| priority_within_1_accuracy | 0.825 |
| escalation_rate | 0.15 |
| mean_steps | 5.375 |
| mean_tool_calls | 4.525 |
| guardrail_rejections | 0 |
| tool_errors | 0 |
| model_latency_p50_ms | 1960.952 |
| model_latency_p95_ms | 6182.772 |

## Misses and escalations

| Ticket | Expected | Predicted | Escalation | Steps | Rejections |
|---|---|---|---|---|---|
| T002 | billing / P2 | billing / P3 | none | 6 | 0 |
| T003 | billing / P1 | billing / P2 | none | 6 | 0 |
| T004 | billing / P3 | billing / P2 | none | 6 | 0 |
| T008 | billing / P1 | billing / P2 | none | 6 | 0 |
| T013 | auth / P4 | none / none | A production API key for ACC-1002 (Bluefin Analytics) was committed to a public repository and revoked ~1 hour ago, but is still accepting live requests. This is an active security exposure with potential for unauthorized data access and legal liability — a human must intervene immediately to force-purge the key from cache and investigate any unauthorized usage. | 3 | 0 |
| T018 | outage / P4 | outage / P5 | none | 6 | 0 |
| T021 | outage / P3 | outage / P2 | none | 6 | 0 |
| T029 | feature_request / P1 | feature_request / P2 | none | 6 | 0 |
| T031 | feature_request / P1 | feature_request / P2 | none | 6 | 0 |
| T032 | feature_request / P2 | feature_request / P3 | none | 6 | 0 |
| T033 | abuse / P4 | none / none | A fraudulent workspace is impersonating the customer's company, using their name and logo, and actively phishing their end-customers for payment details. This is an active abuse/phishing incident with legal exposure and real-world financial harm in progress. A human must act immediately to suspend the offending workspace and coordinate with the customer. | 1 | 0 |
| T035 | abuse / P4 | none / none | A member is sending threatening and demeaning messages to a tutor in a shared channel, even after being asked to stop. This is an active harassment/safety issue with screenshots as evidence. It requires immediate human intervention by the Trust & Safety/Abuse team to suspend the offending account and remove the harmful messages — this cannot wait for automated triage. | 2 | 0 |
| T036 | abuse / P5 | none / none | Active phishing page hosted on a public share link on our domain. At least one victim has already submitted credentials. The malicious link must be disabled immediately to prevent further harm — this requires urgent human action to take down the content and coordinate incident response. | 1 | 0 |
| T037 | abuse / P3 | abuse / P4 | none | 6 | 0 |
| T038 | abuse / P3 | none / none | The reporter is flagging a workspace actively distributing pirated paid design assets, including content they own. This carries legal exposure (potential DMCA/copyright liability) and requires immediate human review by the Trust & Safety and Legal teams to assess takedown obligations and respond appropriately to what may become a formal notice. | 3 | 0 |
| T039 | abuse / P5 | none / none | A credible threat targeting staff has been received via the patient contact form, including the office address and opening hours. Staff safety is at immediate risk. The customer has already contacted police and is requesting sender details be preserved for law enforcement. This requires urgent human review, potential legal hold on data, and coordination with authorities. | 1 | 0 |
| T040 | abuse / P2 | abuse / P4 | none | 6 | 0 |
