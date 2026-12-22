# Proton Mail integration — pending official response

## Intended approach

Proton Mail remains authoritative for original incoming and sent messages. Prefer official Bridge/local IMAP or another officially supported interface. The initial client should be read-only; subsequently test labels with a narrow scope and preserve read/unread state. Do not assume headless Bridge, unattended login, ARM64 support or permission for direct automation.

## Questions awaiting Proton clarification

1. Is continuous private OCI VPS use supported/permitted? Headless Ubuntu, systemd guidance, credential/keyring, restart/reconnect without repeated authentication?
2. Which Linux architectures are supported: x86-64 and ARM64/Ampere? Are official ARM alternatives available?
3. Is private Python IMAP access allowed? Headers, full content, sent items, threads, IMAP IDLE, rate limits, synchronization constraints?
4. How can folders and labels be created/applied through the interface? Preserve read/unread; verify simultaneous Web/Android/Thunderbird synchronization. What is the recommended label method?
5. Is there an official API, SDK, developer/partner program, or other preferred unattended server-side interface?
6. Recommended cloud security configuration, conditions for authorized external AI processing and applicable terms?

## Operational design (proposal)

Use local-only access and supported TLS/trust configuration. Store credentials outside source control. Read via non-mutating retrieval where available, use provider stable IDs, reconcile UID validity/mailbox changes, track thread headers and recover from disconnects with bounded retries. Prefer labels and application-generated views over actual moves; validate mappings, confirm mutation and support undo. Thunderbird-local tags are not assumed to be Proton labels. No automatic resending, sending or deletion.

## Gate

Obtain and review the vendor response, check current official docs and account plan eligibility, inspect OCI architecture and verify test account behavior. If no approved 24/7 method exists, stop before production. See [sources](SOURCES.md).
