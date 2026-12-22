# Feature specification

All features below are planned, not implemented. See [roadmap](ROADMAP.md) for gates.

| Feature | Behavior |
|---|---|
| Continuous mailbox sync | Incoming and sent messages, supported IMAP IDLE or permitted polling; independent of desktop uptime |
| Hybrid filtering | Proton server-side filters and local deterministic rules ahead of optional external AI |
| Prioritization | 0–100 importance, human-readable rationale and configurable priority overrides |
| Multilingual analysis | Finnish summaries of messages in any supported language, configurable output language proposed |
| Thread analysis | Contextual summaries, actual replies, acknowledgments, unresolved inquiries, project grouping |
| Deadlines | Identify explicit dates and requested actions; flag ambiguity rather than invent dates |
| Mailbox organization | Proton labels first; reversible folder moves only after testing and owner approval; preserve read/unread |
| Delivery failure tracking | Distinguish temporary retry from final failure; do not infer delivery from attempts |
| Notifications | Prompt urgent alerts and scheduled daily digests; configurable channel and time |
| Dashboard | Counts, queue age, latest sync, message list, summaries, projects, errors, API usage |
| User preferences | Rules, permitted categories, model and budget selection, notification preferences |
| Manual review | Correct classification, record feedback as rules, pause and undo automation |
| Privacy | Sensitive mail stays local by default; omit attachments, secrets and unnecessary fields |
| Reliability | Deduplication, bounded retries, restart recovery, audit trail and backup/restore |

## Proposed priority bands

- 90–100: urgent; deadlines and critical exceptions.
- 70–89: important; substantive replies and decisions.
- 40–69: regular or action required.
- 0–39: low priority; newsletters and offers.

Priority is not the sole criterion. Explicit user rules, delivery failures and tracked deadlines may independently surface a message.

## Proposed labels and views

Urgent; Important; Action required; Awaiting reply; Projects and development; Delivery failures; Regular; Newsletters and offers. A message may belong to multiple views. Never hide sensitive or uncertain messages automatically. Keep originals accessible in Proton.

## Explicit non-goals

No automatic email sending, automatic follow-ups or resending, permanent deletion, executing attachments or opening email links. No access to other accounts without authorization. AI proposes classifications and actions; it does not make consequential decisions on a user's behalf.
