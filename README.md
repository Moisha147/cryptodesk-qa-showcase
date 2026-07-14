# CryptoDesk — QA Showcase

A curated **QA portfolio sample**: real bug reports and the bug-tracker workflow
from **CryptoDesk**, a desktop crypto-accounting application I test and help
develop. The application source is a **private, closed-source** repository — this
repo publishes only the QA artifacts so the work can be shared as a CV reference.

## What's here

- **[`BUG_REPORTS.md`](BUG_REPORTS.md)** — 6 structured bug reports (Severity,
  Priority, Component, Environment, Steps to Reproduce, Expected/Actual, Evidence,
  Fix reference). Every defect is a **real bug** tied to the actual fix commit in
  the private repo.
- **[Issues](../../issues?q=label%3Abug)** — the same 6 defects filed as GitHub
  issues with `bug` + `severity:` labels, then closed with a comment linking the
  fix commit — showing the full **found → fixed → closed** lifecycle.

> The issues are filed **retrospectively** for portfolio purposes: each bug was
> found and fixed during development; the tracker entries document that work after
> the fact — they do not rewrite project history. This is stated in each issue.

## The defects at a glance

| ID | Component | Severity | How it was found |
|----|-----------|----------|------------------|
| BUG-001 | dependency `notion-client` / core | Blocker | Second-machine test |
| BUG-002 | setup wizard | Critical | Second-machine test |
| BUG-003 | macOS `.app` startup | Critical | Tester feedback (macOS) |
| BUG-004 | arbitrage / Bitget futures | Major | Live end-to-end run |
| BUG-005 | dashboard (Notion formula unwrap) | Major | Code review (false-green test) |
| BUG-006 | setup wizard (Cyrillic paste) | Major | Tester feedback |

## Context on the project under test

- **Stack:** Python 3.10+, `notion-client`, `ccxt`, `requests`, `cryptography`,
  `keyring`; PyInstaller + Inno Setup packaging.
- **Test suite:** 586 pytest tests (unit + mocked-integration), green; `ruff`
  clean. Adapter layer ~84% / core logic ~90% line coverage.
- **CI:** GitHub Actions runs the test suite on every push/PR.

Two of the bugs here (BUG-001, BUG-005) share a QA lesson worth calling out:
**over-simplified mocks produced false-green tests** that hid production defects.
That gap was closed by a project rule requiring test mocks to match the exact
external-API response shape.
