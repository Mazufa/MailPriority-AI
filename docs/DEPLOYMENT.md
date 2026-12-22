# Deployment and operations runbook (planning)

Do not run installations, create resources or deploy until the discovery gate is cleared and explicit authorization is obtained.

## Preparation

- Confirm Proton supported interface, permitted unattended use, architecture and authentication/recovery behavior.
- Inventory OCI privately (Ubuntu version, x86-64/ARM64, CPU/RAM/disk, networking, costs, quota, existing workloads).
- Confirm API account project, model IDs, data handling/residency, budget controls and terms.
- Select dependency versions, service manager, supported TLS and protected secret storage. Separate runtime state from checkout.

## Staged rollout

1. Build and test entirely with fake adapters and synthetic fixtures.
2. Deploy on approved test environment with no public IMAP, restricted management access and no real mail writes.
3. Read-only integration test with approved test data; verify checkpoints, flags, privacy gate and recovery.
4. Limited label mutation pilot with allowlisted labels, verification and undo; no broad folder moves.
5. Enable chosen private management UI and notifications, verify all target clients.
6. Run reboot/reconnect, bounded retry, spend stop, backup/restore and permissions checks.
7. Obtain explicit owner production approval; gradually increase automation. Maintain a dry-run and pause control.

## Monitoring

Track last successful sync, oldest pending job, queue length, API errors/rate limits, usage and spending, disk usage, adapter/service health, last digest and redacted errors. Alert on stale sync or anomaly even when AI is disabled. Document retention and restore checks.

## Recovery

Pause writes and external processing, preserve mail, reconcile pending job and remote-label state, restore encrypted database/settings from supported backups if needed, validate version compatibility and run in read-only mode before resuming. No automatic deletion or replacement of original mail. Updates must preserve user rules and have a rollback path.
