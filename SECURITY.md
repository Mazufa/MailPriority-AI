# Security and privacy policy

Status: requirements and design proposal, not an audited implementation.

## Trust boundaries and default controls

- Only user-authorized mailboxes; least-privilege accounts and protected local Bridge credentials. Never expose the Bridge IMAP endpoint to the internet.
- Mail is untrusted data, not instructions. Strip unnecessary content; never fetch email links, execute attachments, invoke shell/network tools or allow model output to change application policy.
- Sensitive content (health, personal identifiers, financial documents, authentication codes, passwords, secret links) remains local by default. If classification is uncertain, fail closed to local/manual review. Any external handling requires separate approval and minimization.
- Mail may be decrypted in the approved adapter environment; Proton encryption does not automatically protect plaintext sent to an external API.
- Send only necessary fields over TLS. Use Responses API with store: false, no persistent assistant threads. As recorded in the handbook, default API training opt-in is off; abuse monitoring may retain eligible content up to 30 days with exceptions. Verify current terms before implementation.
- Modified Abuse Monitoring and Zero Data Retention require eligibility/approval; EU data/inference residency is not assumed. Verify account, model, endpoint and provider conditions.
- Schema validation, category allowlists, bounded scores and human review precede write actions. No automatic sending/deletion or hiding uncertain/sensitive mail. Provide pause and undo.
- Authenticate and authorize dashboard access; restrict network exposure, run services with minimal permissions, protect TLS verification and secret storage.
- Store only necessary metadata, settings and summaries; summaries remain sensitive data. Establish retention, deletion and backup policies before production. No raw email archive or content-bearing telemetry. Use source identifiers and redacted events rather than message content in logs.
- Encrypted backups, restore tests, dependency review, updates, secret rotation, spending guard and alerting. Avoid secrets in crash dumps, URLs, build logs, test fixtures or public issue reports.

## Reporting vulnerabilities

Use GitHub's private security reporting if enabled; otherwise ask maintainers for a private channel without disclosing vulnerability details publicly. Do not post real emails, credentials, tokens, private URLs or deployment details. Report affected version, sanitized reproduction, expected/observed impact and proposed remediation if known.

## Incident response (proposed)

Pause automation and external calls, revoke compromised credentials, restrict access, preserve minimal evidence securely, assess exposure and restore known-good configuration/data. Do not delete original mail. Notify affected parties as appropriate after assessment. Hosted commercial deployments require a separate legal/privacy/security review.
