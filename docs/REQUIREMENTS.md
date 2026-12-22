# Requirements

## Scope and acceptance mapping

| ID | Requirement | Acceptance evidence |
|---|---|---|
| R01 | Monitor authorized inbound and sent mail continuously | Test restart/reconnect and both directions, desktop disconnected |
| R02 | Hybrid Proton rules + local rules + optional AI | Verify local policy overrides and external eligibility gate |
| R03 | Score 0–100 with explanation and Finnish summary | Schema validation, multilingual synthetic cases |
| R04 | Track deadlines, open inquiries, reply states and projects | Thread fixtures, explicit-date checks, acknowledgment handling |
| R05 | Identify delivery failures including aliases | Temporary/final status fixtures |
| R06 | Synchronize labels and later approved folders | Read/unread preservation, multi-client pilot and undo |
| R07 | Urgent alerts and daily summaries | Configurable schedule, no duplicates or sensitive lock-screen data |
| R08 | Authenticated dashboard and user controls | Review, pause, corrections, budget and status visibility |
| R09 | Privacy, safe automation, no autonomous send/delete | Sensitive and adversarial tests, least-privilege review |
| R10 | Reliability and cost controls | Durable state, retry limits, deduplication, spend gate, restore |
| R11 | 24/7 OCI hosting | Confirm supported architecture, capacity and unattended adapter recovery |

Initial product scope: one authorized mailbox and one operator. Support for additional mail providers, users, UI languages and hosting variants remains a future decision. Performance target scenario: hundreds of messages daily; establish measurable thresholds with the maintainer before live use.

See [features](../FEATURES.md), [security](../SECURITY.md), [testing](TESTING.md).
