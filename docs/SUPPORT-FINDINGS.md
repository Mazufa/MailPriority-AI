# Vendor technical findings

Sanitized summary of the technical inquiries and support response captured in the v1.0 handbook. This is a planning record, not vendor certification or endorsement. Private correspondence and identifiers are not published.

## Proton — awaiting response

Questions cover supported continuous headless VPS use, Linux architecture (ARM64/x86-64), restart and authentication, direct local IMAP usage, IDLE/polling limits, folders and labels, multi-client synchronization, official APIs/SDKs/partner routes and security/terms for authorized external AI processing. See [Proton integration](PROTON-INTEGRATION.md) for detailed questions. No vendor approval has been recorded.

## OpenAI — AI support response received (2026-12-23)

| Question | Reported guidance / follow-up |
|---|---|
| Personal continuous triage | Supported as a general use case if applicable usage policies are followed |
| Minimize application-state retention | Responses or Chat Completions with store: false; avoid persistent thread storage |
| ZDR/MAM | Approval-dependent, not self-service; verify eligibility through appropriate channel |
| EU data/inference residency | Regional options were discussed; actual project/model eligibility and endpoint controls must be verified, not assumed |
| Sensitive correspondence | Operator responsible for policy/law compliance and minimization; redact/exclude sensitive categories |
| Model choice | Lightweight Luna for frequent classification and Sol for difficult work; validate quality; optional Astra as project proposal |
| Spending | Configure available alerts/limits; enforcement may lag, so implement application-side spend controls |
| Structured Outputs | Suitable for schema-constrained classification results, with refusal/incomplete handling |

This response came from an AI support agent and does not establish an individual contract, account entitlement or tested production design. Confirm live documentation, current pricing and settings before real processing. The handbook explicitly qualifies its EU residency statement and notes potential regional pricing premium.

## Next action

When Proton replies, add a sanitized technical summary and approved architecture decision, then clear the discovery gate only after OCI and API settings have been verified.
