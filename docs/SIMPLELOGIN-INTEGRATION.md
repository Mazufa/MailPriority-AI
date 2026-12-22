# SimpleLogin and delivery failure handling

SimpleLogin alias routing is part of the mailbox environment, not yet a direct API integration. Use the approved mailbox adapter to observe authorized delivery reports and message metadata first. No additional SimpleLogin credentials or account permissions are assumed.

## Status tracking

Distinguish send attempt, deferred/retry, final failure, acknowledgment, substantive reply and no known reply. Do not treat absence of a bounce as delivery proof or a tracking statistic as recipient acceptance. Parse structured DSN details where available (action, status, diagnostic code, original ID), associate with the original message using stable identifiers, references or case number; ambiguous cases require review.

Synthetic example: a message addressed to an alias at example.invalid receives SMTP 451 4.7.1, followed later by a final failed status. A temporary 451 alone is not final; once the final report arrives, flag the failure prominently, mark the correspondence as undelivered rather than unanswered, and offer a manual follow-up decision. A 5xx rejection is handled according to the final delivery record. Never automatically resend or change aliases.

Avoid logging alias addresses, account details or actual delivery diagnostics in public reports. Test with fictional delivery status notifications, including retries, duplicate bounces and conflicting evidence.
