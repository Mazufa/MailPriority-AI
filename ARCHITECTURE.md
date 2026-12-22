# System architecture

Design proposal; the supported Proton integration determines the final topology.

```mermaid
flowchart TD
  P[Proton Mail / SimpleLogin] --> I[Approved local mailbox adapter]
  I --> Q[Durable sync and job queue]
  Q --> R[Local rules and privacy gate]
  R -->|eligible minimized content over HTTPS| A[OpenAI Responses API]
  R -->|local-only or manual review| V[Validated classification]
  A --> V
  V --> D[(Minimal SQLite metadata and results)]
  V -->|approved reversible updates| I
  D --> W[Authenticated FastAPI dashboard]
  D --> N[Notifications and daily digest]
  P --> C[Thunderbird / Proton Web / Android]
```

## Component boundaries

- Proton remains the source of truth for original correspondence. SimpleLogin routes aliases. Proton filters may apply first.
- The adapter owns mailbox authentication, read-only ingestion initially, synchronization and verified label operations. If Bridge is accepted, decryption occurs in its local trusted environment; do not expose IMAP publicly.
- Worker discovers messages using a stable account/mailbox identity and provider identifiers, with Message-ID and thread headers as supporting evidence. Persist checkpoints and reconcile moves and resets.
- Local rules inspect metadata and necessary content; a privacy gate denies external processing where sensitive or uncertain. No attachments by default.
- Model router chooses the smallest validated model, escalating only when needed and permitted by budget. No model tool access, network operations or mailbox commands.
- Validate structured output against an allowlist and schema; separate model recommendations from authorized state changes.
- Store metadata, approved results, settings, job state and minimal audit events. The dashboard links users to the original message where supported.
- Apply labels before considering folder moves; verify changes, preserve flags and record reversible operations. Notify only after durable successful processing. On error, retain originals.

## Lifecycle

Discover → deduplicate → preprocess → privacy check → local classification or eligible AI analysis → validate → persist → authorized sync → notify → finalize. Each stage can be resumed safely; transient errors enter bounded backoff, permanent/ambiguous errors enter review. An uncertain external API outcome cannot guarantee exactly-once billing; reconcile and avoid blind retries.

## Process and network model

Separate background worker and web service on Ubuntu, with an approved local mailbox adapter. An encrypted authenticated management path is required; external AI traffic uses HTTPS. Existing host and architecture are unverified. A failure in web UI or desktop clients must not stop background processing. See [infrastructure](INFRASTRUCTURE.md).
