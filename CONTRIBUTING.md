# Contributing

This public GPL-3.0 project is currently in discovery. Documentation corrections are welcome; implementation must wait for the Proton response and maintainer approval of the integration design.

1. Read the [status](docs/PROJECT-STATUS.md), [decisions](docs/DECISIONS.md), [roadmap](ROADMAP.md) and [security policy](SECURITY.md).
2. Discuss changes via issues or a PR. Use focused feature/docs branches and meaningful commits. Do not merge to main without maintainer approval.
3. Document assumptions, dependencies, alternatives, test coverage and failure/rollback behavior.
4. After the implementation gate, use synthetic fixtures, mocks and deterministic unit tests first. Never run against real production correspondence in CI.
5. Keep dependency versions reproducible and compatible with the project's license. Review licenses before adding dependencies. Submit only material you are authorized to distribute under the project license.

English is the proposed shared documentation language. Finnish summaries are the initial product requirement; additional locale support is proposed. Never commit actual personal correspondence, private support tickets, account identifiers, server IPs, API keys, database dumps or private configuration. Use example.invalid or other reserved domains for fictional examples. The repository is public, including PRs and branches.

Security findings should be reported privately per [SECURITY.md](SECURITY.md). No purchases, deployment, live mailbox changes or public port changes may occur as part of a contribution without explicit authorization.
