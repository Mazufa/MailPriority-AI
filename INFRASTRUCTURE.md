# Infrastructure and hosting

## Primary deployment target

Oracle Cloud Infrastructure (OCI), Ubuntu VPS, independently of any desktop or smartphone. Actual VM shape, region, CPU architecture, vCPU, RAM, free disk and resource quotas are **unknown until inventoried**. No live server data is published.

| Component | Proposal / constraint |
|---|---|
| Compute | Existing suitable OCI VM preferred; evaluate actual resources before reserving capacity |
| Architecture | ARM64 Ampere or x86-64 Intel/AMD; handbook records Linux ARM Bridge support as unconfirmed/unsupported at planning time; verify with Proton |
| OS | Ubuntu Server; supported version to be selected after compatibility review |
| Mail access | Proton-approved Bridge/IMAP or official alternative; loopback/local-only; verify headless authentication and recovery |
| Backend | Python + FastAPI, independent persistent worker |
| Persistence | SQLite for first single-user version, durable volume; PostgreSQL if measured scale/concurrency requires it |
| Supervision | Service manager such as systemd; controlled restart/backoff and health monitoring; Docker option subject to validation |
| Networking | TLS, least privilege, restricted management path; no public IMAP, no new public endpoints without approval |
| Secrets | Protected runtime configuration/keyring, outside Git and logs; separate credentials per environment |
| Backups | Encrypted metadata/settings backups, documented retention and tested restore; no unnecessary mailbox mirror |
| AI | HTTPS to approved OpenAI API endpoint; no local GPU requirement for API inference |

## Inventory before implementation

Record OS/version, CPU architecture, vCPU/RAM/disk available, filesystem and permissions, connectivity, time synchronization, running services, provider limits and costs, and supported adapter installation/restart procedure. Keep instance IDs, hostnames, IPs, SSH keys and exact deployment inventory private. Do not alter unrelated workloads.

## Decision tree

1. If Proton confirms unattended integration on the current architecture and resources suffice, prefer a single VM.
2. If official Bridge requires x86-64, inspect an existing compatible resource or propose an explicitly approved new VM.
3. If an official alternative API/interface is available, evaluate its capabilities, terms and security first.
4. If there is no supported reliable 24/7 integration, hold production and reassess without bypassing restrictions.

No new VM, public port, paid subscription or production deployment until explicitly approved. See [deployment](docs/DEPLOYMENT.md) for rollout and recovery.
