# CryptoDesk — Bug Reports (QA Portfolio Sample)

> Real defects found during development, testing on second machines, and live
> ("боевой") end-to-end runs of the CryptoDesk desktop app. Every report is tied
> to the actual fix commit in this repository. Where the exact reproduction
> values were restored after the fact from the fix diff / commit message, this is
> marked **(reconstructed from fix &lt;hash&gt;)**.
>
> Reported by: Moisha · Compiled: 14.07.2026

---

## BUG-001

**ID:** BUG-001
**Title:** [deps / core.notion_client] Runtime dies on 2nd machine — `notion-client` 2.7 drops the `databases.query` API the whole app is built on
**Severity:** Blocker
**Priority:** P1
**Component / Module:** dependency `notion-client` → `core/notion_client.py` (`discover_database_ids`), affects NFT / arbitrage / promo / archiver — every sync path
**Environment:** Windows 11, CryptoDesk build ~0.1.1, Python 3.11, `notion-client` 2.7.0, Notion API version `2022-06-28`
**Reproducibility:** Always (with `notion-client` ≥ 2.5)
**Preconditions:** App configured with a valid Notion integration token; `notion-client` upgraded to 2.5+ (2.7.0 was locked in during a dependency refresh).

**Steps to Reproduce:**
1. Install the build shipped with `notion-client` 2.7.0.
2. Run the setup wizard / engine so it tries to discover the Notion databases ("Поиск баз" / database discovery).
3. Observe the discovery / query step.

**Expected Result:** App discovers workspace databases and starts syncs, same as on the developer machine.

**Actual Result:** Database discovery fails immediately with `body.filter.value should be page or data_source`. `notion-client` 2.5+ switched to Notion's new *data sources* API — `databases.query` no longer exists and `search` no longer accepts `object="database"`. Because the entire codebase targets the `2022-06-28` API, `discover_database_ids` and every downstream sync (NFT, arbitrage, promo, archiver) break — the runtime is dead on the affected machine.

**Evidence:** Error string `body.filter.value should be page or data_source`; commit message of `4eb6db6`. **Notably the unit tests stayed green** — they mock `databases.query`, so the missing-method regression was invisible to CI (documented QA gap; became CLAUDE.md §11 rule "mocks = real API shape").

**Root cause:** Silent breaking change in a minor-version dependency bump, not covered by mocked tests.

**Status:** Fixed
**Fix reference:** `4eb6db6` — pinned `notion-client < 2.5` (rolled back to 2.4.0), lockfile reverted, `.exe` + installer rebuilt. Migration to the data-sources API filed as a separate Phase 2 task.
**Reported by / Date:** Moisha · discovered on a second test machine, fixed 15.06.2026

---

## BUG-002

**ID:** BUG-002
**Title:** [scripts/setup_wizard] Setup wizard hangs as an invisible "phantom" process on second launch — only a reboot recovers
**Severity:** Critical
**Priority:** P1
**Component / Module:** `scripts/setup_wizard.py` (`WizardApp` / `main`)
**Environment:** Windows 11 (reproduced on a 2nd machine), packaged build via PyInstaller `--windowed` + `customtkinter` (with `darkdetect` appearance listener)
**Reproducibility:** Always (on affected machine, from 2nd launch onward)
**Preconditions:** App packaged with PyInstaller `--windowed`; setup wizard already opened and closed once.

**Steps to Reproduce:**
1. Launch the setup wizard, then close its window.
2. Launch the setup wizard a second time.
3. Observe process state and whether a window appears.

**Expected Result:** Wizard window opens again normally.

**Actual Result:** Process hangs — no window is shown, the process stays alive in the background, and only a system reboot restores the ability to open it. Two contributing causes: (a) `PyInstaller --windowed` + `customtkinter`/`darkdetect` left background threads alive, so the process never exited after the window closed and blocked the next launch; (b) on relaunch the window could also open *behind* the active window ("окна не видно").

**Evidence:** Commit message of `bfd71a0`; fix adds a forced `os._exit(0)` after `mainloop()` and a `_bring_to_front()` (lift / topmost / focus_force) on startup. (reconstructed from fix `bfd71a0`)

**Status:** Fixed
**Fix reference:** `bfd71a0`
**Reported by / Date:** Moisha · found on 2nd machine, fixed 15.06.2026

---

## BUG-003

**ID:** BUG-003
**Title:** [macOS / main] Double-clicking the .app shows nothing — engine exits silently when `config.enc` is missing
**Severity:** Critical
**Priority:** P2
**Component / Module:** `main.py` (startup branch), macOS `.app` bundle
**Environment:** macOS Sequoia, Apple Silicon (arm64), CryptoDesk `.app` built in CI, packaged with PyInstaller `--windowed`
**Reproducibility:** Always (fresh macOS install with no `config.enc`)
**Preconditions:** First run on macOS; no `config.enc` yet. Unlike Windows (where the Inno installer runs `--setup` post-install), macOS has no installer step to launch the wizard.

**Steps to Reproduce:**
1. On a fresh Mac, get past Gatekeeper ("Open Anyway") and double-click `CryptoDesk.app`.
2. Wait for the app to start.
3. Observe the UI.

**Expected Result:** First launch opens the setup wizard so the user can configure the app.

**Actual Result:** "The .app opens but nothing is displayed." Double-click starts the engine with no arguments; `Config.load` throws on the missing `config.enc`; the process exits with the error written only to `stderr`, which is invisible under `--windowed`. The user sees a silent no-op and assumes the app is broken.

**Evidence:** Mac tester feedback quoted in commit `f3736be` / decisions.md 2026-07-12; fix routes "no args + no `config.enc`" to the GUI wizard and adds `_alert_macos()` to surface config/license/schema errors via a tkinter dialog on macOS.

**Status:** Fixed
**Fix reference:** `f3736be` (+5 tests in `tests/test_main_first_run.py`). Open follow-up: CI build is arm64-only, Intel Macs not yet covered.
**Reported by / Date:** Moisha (via Mac tester) · fixed 12.07.2026

---

## BUG-004

**ID:** BUG-004
**Title:** [modules/arbitrage · adapters/bitget_futures] Auto-close never triggers for Bitget hedge-mode positions — net position never zeroes out
**Severity:** Major
**Priority:** P2
**Component / Module:** `modules/arbitrage.py` (`_compute_leg_pnl` / net calc), `adapters/bitget_futures.py`
**Environment:** Windows 11, CryptoDesk Phase 1, `ccxt` (Bitget USDT-M futures), Bitget account in **hedge mode**; read-only API keys
**Reproducibility:** Always (Bitget account in hedge mode)
**Preconditions:** An arbitrage position with one leg on Bitget futures in hedge mode (e.g. Binance short / Bitget long); the position is later closed on the exchange.

**Steps to Reproduce:**
1. Open a two-leg arbitrage position with the Bitget leg long in hedge mode.
2. Close the Bitget leg on the exchange.
3. Let the arbitrage detector/module run and re-evaluate the position.

**Expected Result:** The module detects the leg is flat (net ≈ 0), auto-closes the Notion position row, and computes Exit Spread.

**Actual Result:** Auto-close does not fire; the position stays "open" and Exit Spread is never computed. In hedge mode Bitget reports `side` as the *position direction* (long ⇒ always `buy`), while the actual action (open/close) is in `tradeSide` (open/close). The code computed net position from `buy`/`sell`, so a `close-long` arrived as another `buy`, net never returned to ~0, and the close condition was never met.

**Evidence:** Commit `004dff3` message ("net не обнулялся, авто-закрытие не срабатывало") and diff — fix propagates `trade_side` from `tradeSide` and classifies net/entry-exit by it (with a `buy`/`sell`+direction fallback for Binance/spot). **Verified live:** "позиция H (Binance short / Bitget long) авто-закрылась, Exit Spread теперь считается."

**Status:** Verified (confirmed by live run)
**Fix reference:** `004dff3` (+ tests, suite 409 passed at the time)
**Reported by / Date:** Moisha · found in live end-to-end run, fixed 13.06.2026

---

## BUG-005

**ID:** BUG-005
**Title:** [modules/dashboard] Promo niche Realized P/L always shows 0 — Notion formula field read as a flat number
**Severity:** Major
**Priority:** P2
**Component / Module:** `modules/dashboard.py` (`_num`), later centralized in `core/notion_props.py`
**Environment:** Windows 11, CryptoDesk Phase 1.4 (Dashboard/Сводка), Notion API `2022-06-28`
**Reproducibility:** Always (whenever the summed field is a Notion formula/rollup)
**Preconditions:** Promo niche rows have a `Net` value stored as a **formula** column; the monthly Dashboard (Сводка) aggregates it.

**Steps to Reproduce:**
1. Have Promo records whose `Net` is a Notion formula field with a non-zero value.
2. Run the Dashboard aggregation for the current month.
3. Read the Promo niche Realized P/L in the summary.

**Expected Result:** Promo Realized P/L reflects the real sum of `Net` across the niche.

**Actual Result:** Promo Realized P/L is always **0**. `dashboard._num` read the `Net` property as a flat `{"number": ...}`, but Notion returns formula values wrapped as `{"formula": {"type": "number", "number": X}}`. The unwrap missed, every value read as 0, and the niche total collapsed to 0.

**Evidence:** decisions.md 2026-06-10 item 1 ("dashboard._num читал поле-формулу `Net` как плоский number → Realized P/L ниши Promo всегда 0"). This is the canonical **false-green test** case — the original `test_dashboard` mock used the simplified `{"Net": {"number": X}}` shape, so the test passed while production was wrong. Fix added `core/notion_props.num` (unwraps formula/rollup) and corrected the mock to the real API shape.

**Status:** Fixed
**Fix reference:** code-review batch 2026-06-10 (see decisions.md; `core/notion_props` introduced). Documented as the origin of CLAUDE.md §11 rule "mocks = exact API shape."
**Reported by / Date:** Moisha (via code review) · fixed 10.06.2026

---

## BUG-006

**ID:** BUG-006
**Title:** [scripts/setup_wizard] Cyrillic keyboard layout: Ctrl+V won't paste the license key into the wizard — tester locked out
**Severity:** Major
**Priority:** P2
**Component / Module:** `scripts/setup_wizard.py` (input field key bindings)
**Environment:** Windows 11, CryptoDesk build ~0.1.1, `customtkinter` wizard, **Cyrillic keyboard layout active**
**Reproducibility:** Always (with a Cyrillic layout selected)
**Preconditions:** Setup wizard open on the license-key entry step; system keyboard on a Cyrillic (RU/UA) layout; license key on the clipboard.

**Steps to Reproduce:**
1. Copy the license key to the clipboard.
2. In the wizard's license-key field, switch the keyboard to a Cyrillic layout.
3. Press Ctrl+V to paste.

**Expected Result:** The license key is pasted into the field.

**Actual Result:** Nothing pastes. Ctrl+V was bound to the produced *character* rather than the physical key code; on a Cyrillic layout Ctrl+V emits a Cyrillic symbol, so the paste binding never matched. The tester could not enter the license key at all → could not finish setup.

**Evidence:** Commit `99a96cd` message ("На кириллической раскладке Ctrl+V биндился на символ и не срабатывал — тестер не мог вставить лицензионный ключ"); fix binds Cut/Copy/Paste/Select-All by key code and adds a right-click context menu (RU/EN/UA). (reconstructed from fix `99a96cd`)

**Status:** Fixed
**Fix reference:** `99a96cd` (same commit also fixes the installer's install-folder page not appearing on upgrade, `DisableDirPage=no`)
**Reported by / Date:** Moisha (tester feedback) · fixed 03.07.2026

---

## Summary

| ID | Component | Severity | Status | Fix commit |
|----|-----------|----------|--------|------------|
| BUG-001 | deps `notion-client` / `core.notion_client` | Blocker | Fixed | `4eb6db6` |
| BUG-002 | `scripts/setup_wizard` | Critical | Fixed | `bfd71a0` |
| BUG-003 | macOS `.app` / `main.py` | Critical | Fixed | `f3736be` |
| BUG-004 | `modules/arbitrage` · `adapters/bitget_futures` | Major | Verified | `004dff3` |
| BUG-005 | `modules/dashboard` (Notion formula unwrap) | Major | Fixed | code-review 2026-06-10 |
| BUG-006 | `scripts/setup_wizard` (Cyrillic paste) | Major | Fixed | `99a96cd` |

---

### Note on scope / honesty

- These 6 are the highest-value, most distinct defects. Other real fixes exist in
  history and can be added if needed — e.g. **NFT sale P/L wrongly included the
  counterparty's gas** when the transaction was sent by the buyer, not us
  (`2c36b72`, `175f5b8`; Major, data-correctness).
- BUG-005 and part of BUG-001's lesson share the same root theme: **over-simplified
  mocks hid production bugs** (false-green tests). That gap was closed by a project
  rule requiring mocks to match the exact Notion API response shape.
- Development is AI-assisted (Claude Code); the QA contribution reflected here is
  reproduction, live end-to-end runs, second-machine testing, and root-cause
  triage that turned each symptom into a tracked fix.
