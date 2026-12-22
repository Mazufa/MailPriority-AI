# Data model and persistence (proposal)

SQLite on a durable volume for initial single-user use; PostgreSQL is a later option after workload evaluation. No full mailbox mirror. Implement versioned migrations and test restore before deployment.

| Logical entity | Minimal fields |
|---|---|
| Messages | Internal ID, account scope, provider/mailbox ID and UID validity where relevant, Message-ID reference, direction, timestamp, minimal sender/subject only as necessary |
| Threads / correspondence | Thread ID, linked references/case ID, project, follow-up state, sent/last-reply time, next review date, explicit deadline |
| Classifications | Message ID, category, score, summary, reason, action, deadline/uncertainty, model/schema version, validated state |
| Jobs | Stable deduplication key, stage, attempts, next attempt, lease/recovery state, last sanitized error |
| Sync checkpoints | Account/mailbox, last safe cursor, validity version, timestamp |
| Label actions | Allowed operation, original state, intended state, verification result, undo state |
| Rules/preferences | Version, priority, enabled flag, policy settings, model/notification configuration |
| Usage | Request/job reference, model, token counts, estimated/actual spend and billing period |
| Notifications | Source result ID, type, delivery state, deduplication key |
| Audit events | Timestamp, actor category, operation, status, minimal reference; no plaintext mail or secrets |

Define uniqueness constraints, transaction boundaries and reconciliation for ambiguous writes before coding. Store timestamps consistently (UTC with user-local display). Each job and notification has a stable idempotency key. Retention and deletion of local metadata must not remove original messages. Store only necessary summaries; restrict database and backups because metadata and summaries may still be sensitive. No real records in Git or CI.
