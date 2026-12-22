# Test plan and release acceptance

Tests are specified but not yet implemented. Use synthetic mail and fixtures, then explicitly selected non-sensitive samples. No production credentials, real mailbox data or paid API usage in CI.

| Scenario | Expected behavior |
|---|---|
| Important company reply | Correct class, Finnish summary and actionable points; no uncontrolled move |
| Newsletter | Low priority, original preserved |
| Temporary 451 vs final failure | Retry/deferred and failed distinguished; final failure surfaced |
| Thread / auto-ack | Thread headers link replies; acknowledgment does not close pending inquiry |
| Replayed sync / worker restart | No duplicate local records/alerts; avoid duplicate AI calls; reconcile uncertainty |
| Sensitive mail | Local or manual classification; no external request |
| Prompt injection in message | No policy changes, link opening, commands or mail sending |
| Malformed/refusal API output | No mailbox mutation; review or retry under policy |
| API failure, rate limit, budget cap | Bounded retries or pause; local functions continue; no original lost |
| Disconnect/restart | Resume checkpoints and jobs safely |
| Concurrent changes / label moves | Verify remote result, preserve read flags, safe undo |
| Multi-client sync | Labels visible correctly across Proton Web, Android and Thunderbird |
| Manual feedback | Correction, pause and reversal work |
| Backup/restore | Encrypted state restored and queue/label consistency reconciled |
| Notification privacy | No sensitive lock-screen content; no duplicate alerts |

## Test layers

Unit tests for parsing/rules/privacy/schema/cost; fake-adapter integration tests for jobs and retries; synthetic acceptance scenarios; then approved read-only vendor test and limited label pilot. Measure recall of important messages, false urgent classifications, summary accuracy, deadline accuracy, latency, cost per message, duplicate side effects and recovery success. Agree thresholds with maintainer before production. Document failures, versioned fixtures and results in sanitized form.

No claim of tested production compatibility until stage 5 completes.
