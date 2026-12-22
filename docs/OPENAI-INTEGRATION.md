# OpenAI integration and cost planning

This describes the handbook's proposed implementation and historical assumptions as of 2026-12-23, not independently verified current pricing, model availability or account eligibility.

## API and model routing

Use Responses API with Structured Outputs, strict JSON Schema and store: false. Avoid persistent assistant threads and unnecessary state. No tools or autonomous actions. Local rules and privacy gate precede every request; no attachments by default.

| Proposed model ID | Role | Handbook input / output USD per 1M tokens |
|---|---|---|
| gpt-6-luna | High-volume bounded triage | 0.10 / 0.50 |
| gpt-6.2-sol | Difficult messages, threads, summaries | 2 / 10 |
| gpt-6.3-astra | Optional exceptional analysis; disabled automatic use | 8 / 40 |

Verify IDs, entitlements, model behavior and live prices before any activation. Make model selection configurable. Escalate only if uncertainty/complexity warrants it and policy and budget permit. Evaluate against labeled synthetic and approved non-sensitive cases.

## Proposed output contract

Required fields: category (allowlisted enum), importance_score (integer 0–100), summary_fi (short Finnish summary), rationale, suggested_label (allowlist or null), suggested_action (text or null), deadline (explicit date or null), deadline_uncertain (boolean). Optional logical fields: confidence, delivery_failure_code, reply_status, language. Define strict nullable fields and versioned schema at implementation time. Reject unsupported dates and malformed/partial/refusal outputs; never execute returned paths or commands. Treat email text as untrusted data.

## Budget example

200 messages/day x 30 = 6,000. Assume 1,000 input/150 output tokens per Luna request, and 10% additionally use Sol with the same counts.

- Luna: 6M x $0.10 + 0.9M x $0.50 = $1.05/month.
- Sol: 0.6M x $2 + 0.09M x $10 = $2.10/month.
- Total $3.15/month, excluding extra analyses, reasoning tokens, taxes, hosting and any regional premium.

Proposed dedicated API project, $5/month spending target with alerts at 50/80/100%. Verify provider controls and whether they enforce a hard limit; never depend on alerts alone. Implement an application-side conservative spend reservation/check before calls, track actual reported usage, stop AI jobs at cap and keep local rules/digests operational. Reconcile failed/ambiguous requests; no blind retries or automatic cap increase. No paid activation without approval.

## Data handling

The handbook records no training by default unless opted in; store: false is not equivalent to zero retention. Abuse monitoring logs may retain content up to 30 days subject to exceptions. Modified Abuse Monitoring and ZDR require eligibility/approval. EU residency/inference use requires verifying project eligibility and supported models/endpoints; the handbook mentions a possible 10% premium. Check current policies and prices before handling real data. Minimize outgoing content, block sensitive categories by default and keep protected local runtime data out of Git. See [security](../SECURITY.md) and [sources](SOURCES.md).
