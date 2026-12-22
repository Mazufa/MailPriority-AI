# Thunderbird, Proton Web and Android

Thunderbird remains the main desktop email client. The OCI service must not depend on Thunderbird being running. Proton Mail Web and Android users should see compatible labels/folders after supported synchronization. Thunderbird-native tags must not be assumed to synchronize as Proton labels.

## Planned companion extension (optional)

A MailExtension could provide a dashboard shortcut, scores, summaries, tracking and feedback through an authenticated service interface. It must not be required for ingestion, external AI processing or notifications. Request minimal permissions; avoid bulk message export, privileged arbitrary code or credential handling. Evaluate API capabilities and current version compatibility before development. No extension is implemented yet.

## Validation

Test same-message visibility and label updates across the three clients; preserve read/unread state, ensure labels are not duplicates, confirm undo and concurrent changes, and verify offline/reconnect behavior. Test the service while Thunderbird is closed. Consult official Proton and Mozilla references in [sources](SOURCES.md).
