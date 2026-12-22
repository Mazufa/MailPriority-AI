# MailPriority AI

AI-powered, self-hosted 24/7 email management, intelligent prioritization, multilingual summaries and correspondence tracking for Proton Mail, SimpleLogin and Thunderbird, using the OpenAI API.

**Status: planning / technical discovery (2026-12-23).** No working application, supported cloud mailbox integration or production deployment is claimed. Implementation is blocked until Proton responds and the technical feasibility review is complete.

## Vision

Important correspondence should not disappear among hundreds of newsletters and routine messages. A continuously running service on Oracle Cloud Infrastructure (OCI) should monitor authorized incoming and outgoing mail, combine deterministic rules with AI analysis, and present prioritized information even when the desktop is off. Initial summary language is Finnish regardless of input language; configurable localization is a proposed extension.

## Planned capabilities

- Importance scores (0–100), explanations, categories, summaries, action suggestions and explicit deadlines.
- Proton labels and folders synchronized to Thunderbird, Proton Mail Web and Android, subject to verified integration support.
- Track inquiries, real replies, automated acknowledgments and delivery failures, including alias-related failures.
- Urgent notifications, scheduled daily digests, dashboard, manual feedback and configurable model/budget settings.
- Privacy-first processing, local filtering, recoverable job queue, reversible organization, no autonomous sending or deletion.

## Proposed architecture

Proton Mail / SimpleLogin → approved mailbox integration → Ubuntu OCI worker (Python, local rules, privacy gate, SQLite) → OpenAI Responses API for eligible minimized content → validated decisions → Proton labels and dashboards. FastAPI serves an authenticated web interface. Thunderbird remains an independent mail client. The initial deployment is single-user; PostgreSQL and additional hosting modes are later options.

## Documentation

| Topic | Document |
|---|---|
| Requirements and features | [Requirements](docs/REQUIREMENTS.md), [Features](FEATURES.md) |
| Architecture and infrastructure | [Architecture](ARCHITECTURE.md), [Infrastructure](INFRASTRUCTURE.md) |
| Integrations | [Proton](docs/PROTON-INTEGRATION.md), [OpenAI](docs/OPENAI-INTEGRATION.md), [SimpleLogin](docs/SIMPLELOGIN-INTEGRATION.md), [Thunderbird](docs/THUNDERBIRD-INTEGRATION.md) |
| Data and privacy | [Database](docs/DATABASE.md), [Security](SECURITY.md) |
| Product UI | [User interface](docs/UI.md) |
| Delivery | [Roadmap](ROADMAP.md), [Testing](docs/TESTING.md), [Deployment](docs/DEPLOYMENT.md) |
| Project context | [Status](docs/PROJECT-STATUS.md), [Decisions](docs/DECISIONS.md), [Support findings](docs/SUPPORT-FINDINGS.md), [Sources](docs/SOURCES.md) |
| Community and business | [Contributing](CONTRIBUTING.md), [Commercialization](COMMERCIALIZATION.md), [Changelog](CHANGELOG.md) |

## Getting started

This is a documentation-only scaffold. There is nothing to install or run yet. Read the status and roadmap before opening a development PR. Never enter real mailbox credentials or API keys into the repository. No production setup, paid resource provisioning or live-mail access is authorized by these documents.

## License

GNU General Public License, version 3. See [LICENSE](LICENSE). Commercial use is intended; distribution must respect the license. Vendor names refer to intended integrations, not endorsement or partnership.
