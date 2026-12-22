# Delivery roadmap

No delivery date is promised. The earlier handbook estimate of 1–2 hours concerned a narrow local prototype, not a fully validated service. This initialization PR is documentation only.

| Stage | Work / exit gate | Status |
|---|---|---|
| 0 Discovery | Proton response received and reviewed; OCI compatibility/capacity verified; API availability, privacy and spending controls approved | In progress |
| 1 Foundation | Public GPL-3.0 repository (private runtime data), documented structure, settings templates, unit tests and synthetic fixtures | Documentation scaffold only |
| 2 Engine | Rules, JSON schema, model routing, summaries, durable idempotent jobs and safe errors tested without real mail | Blocked |
| 3 Integration | Official approved Proton adapter; read-only test first, then limited reversible label pilot | Blocked |
| 4 UI/digests | Dashboard, thread tracking, manual feedback, notification channel, daily digest and costs | Blocked |
| 5 OCI validation | Restart/reconnect, permissions, backup/restore, label sync and monitoring tested | Blocked |
| 6 Production | Explicit owner approval; staged rollout, review quality and rollback readiness | Blocked |

## Prioritized backlog

- Confirm Proton support questions listed in [Proton integration](docs/PROTON-INTEGRATION.md).
- Record sanitized decision and update handbook after response.
- Verify eligible API models, pricing, project controls, regional settings and data handling.
- Agree test fixtures, output schema, scoring bands and measurable acceptance thresholds.
- After discovery gate, build adapter interfaces and fake mailbox; implement worker and classifier; add verification and CI.
- Pilot with dedicated non-sensitive test data; start in read-only/dry-run mode.
- Validate synchronization and notifications on all target clients, then deploy only with owner approval.

Later, subject to review: configurable languages, PostgreSQL, optional Thunderbird companion extension, portable deployment packages and commercially supported hosting. Multi-user service requires a separate tenancy, privacy and operations design.
