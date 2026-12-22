# Decision log

| Decision | State | Rationale |
|---|---|---|
| Independent project | Agreed | Keep separate from unrelated applications and infrastructure |
| OCI as primary hosting target, 24/7 | Agreed goal | Independent of desktop/Thunderbird |
| Hybrid Proton filters + local rules + OpenAI API | Agreed direction | Deterministic controls plus semantic analysis |
| Initial Finnish summaries | Agreed | Understand mail across languages |
| Public repository, GPL-3.0, commercial intent | Agreed after handbook | Supersedes original private-repo plan; private data remains private |
| No autonomous sending/deletion | Agreed | Preserve user agency and data |
| Feature branches, PRs, owner-approved main merges | Agreed | Reviewable development |
| Python/FastAPI, SQLite, worker/service separation | Proposed | Lightweight single-user architecture |
| Proton-approved adapter | Open | Await provider response; do not assume Bridge headless or ARM support |
| Luna/Sol/Astra configuration, Responses structured JSON | Proposed, verify | Cost-effective model routing |
| $5/month cap target, 50/80/100% alerts | Proposed | Budget control; validate actual provider enforcement |
| Labels before moves | Proposed | Reversible organization after test |
| Notification channel, retention, locale extension | Open | User approval and privacy assessment |

New decisions should state date, evidence, status, alternatives, impact and approval. Update this log and roadmap after vendor response; do not silently convert assumptions into confirmed facts.
