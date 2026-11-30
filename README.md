# thee_trito bot

[![Release](https://img.shields.io/github/v/release/TRITO-THEE/thee-trito-bot?color=2563EB&label=latest%20release)](https://github.com/TRITO-THEE/thee-trito-bot/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-blue)](https://github.com/TRITO-THEE/thee-trito-bot/releases/latest)
[![Excel](https://img.shields.io/badge/Excel-2010%20to%20Microsoft%20365-10B981)](https://github.com/TRITO-THEE/thee-trito-bot/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary-red)](#)

Windows desktop auto-coding and spreadsheet automation bot for natural human-paced typing, automated project writing in Visual Studio Code, and live Microsoft Excel 2010–365 / headless workbook & data-cleaning automation.

---

## Quick Download

| Asset | Version | Size | Download |
|---|---|---|---|
| `thee_trito_bot_Setup.exe` | **v2.0.0** | 69.08 MB | [**Download Windows Setup Wizard**](https://github.com/TRITO-THEE/thee-trito-bot/releases/download/v2.0.0/thee_trito_bot_Setup.exe) |

### Integrity Verification (SHA-256)
Verify downloaded installer integrity in PowerShell before running:
```powershell
Get-FileHash .\thee_trito_bot_Setup.exe -Algorithm SHA256
# Expected SHA-256:
# e68dd064f02cbf7435127520aac7ef58929e0535e995ef31799dbe9c132ad90c
```

---

## Key Features

- **Universal Excel 2010–Microsoft 365 Compatibility**: Version-safe COM layer (`com_compat`) automatically supports Excel 2010 (`v14.0` MDI), Excel 2013 (`v15.0` SDI), Excel 2016/2019 (`.formula` fallback), and Microsoft 365 (`.formula2`), with universal Excel 2010-safe formulas and `XLMAIN` Focus Guard.
- **Human Analyst Mode & Physical Mouse Glide**: Builds spreadsheets like a senior analyst—executing `Ctrl+T` native Excel Tables, `Ctrl+D` column formula fill-down, `Alt+=` AutoSum, `Ctrl+B` / `Ctrl+Shift+$` / `Ctrl+Shift+%` shortcuts, WPM-scaled inter-cell & analyst pacing (`15`–`60 WPM`), smooth bounds-safe physical mouse gliding over active cells & ranges, select-then-insert Charts, and native PivotTables (`Version=14`).
- **7-Stage Institutional Data Cleaning Pipeline + 3 Built-In Dirty Datasets**: Switch seamlessly in **Excel Studio** to clean messy `.csv` or `.xlsx` files (or showcase 3 built-in dirty datasets: E-Commerce Orders, Bank Transactions, Clinic Survey Records). Preserves `Raw_Import`, audits/removes duplicates (`COUNTIF` + `RemoveDuplicates`), cleans whitespace & invisible characters (`PROPER(TRIM(CLEAN(SUBSTITUTE(...,CHAR(160)," "))))`) + Paste Values, standardizes blanks & parenthesized negatives, applies Conditional Formatting, and builds `Analytics_Dashboard` KPIs & charts (plus Fast Headless `openpyxl` mode).
- **8 Built-In Enterprise Excel Workbooks (Flagship 10-Sheet 3-Statement & DCF Model)**:
  - **Enterprise 10-Sheet 3-Statement & DCF Valuation Model (Long Session)** (`Corporate Finance (Flagship)`) — 2,262 cells, 1,514 Excel 2010–365 formulas, 5×5 WACC × Terminal Growth sensitivity matrix, 15 KPI ratios, and 4 native charts
  - Corporate 12-Month Financial & Cashflow Model (`Finance`)
  - Retail Sales & Inventory Analytics Workbook (`Retail & Operations`)
  - University Course & GPA Analytics Workbook (`Education & Analytics`)
  - Loan Amortization & Debt Payoff Model (`Finance`)
  - Double-Entry General Ledger & Balance Sheet (`Accounting`)
  - Enterprise HR Payroll & Overtime Register (`HR & Finance`)
  - Enterprise Project Budget & Milestone Tracker (`Project Management`)
- **Non-Intrusive Passive Focus Guard (VS Code & Excel)**: Switching to Chrome, File Explorer, Notepad, or another app mid-run pauses cleanly (`Paused — Waiting for VS Code` / `Paused — Waiting for Excel`) without stealing focus back until you manually switch back.
- **Smart Check-First PC Setup Wizard & 1-Click VS Code Installer**: Verifies runtime dependencies, `%APPDATA%` storage, VS Code, and Microsoft Excel availability before offering any action—auto-fixing session/User PATH if needed, or installing VS Code silently when missing.
- **Automatic VS Code Launch & Focus**: Clicking **Start Build**, **Resume Saved Session**, or **Start Typing** automatically launches and focuses VS Code (opening your target workspace cleanly) if it is not open yet.
- **Built-In Starter Projects, Snippets & Continuous Loop**: Start coding or building spreadsheets immediately with continuous-loop support until stopped (`F9`, `Esc`, or **Stop**).
- **Windows Setup Wizard (`thee_trito_bot_Setup.exe`) & Instant `--onedir` Launch**: Dark-mode Inno Setup installer preserving `%APPDATA%\thee_trito_bot\config` across upgrades, with Hide-to-Tray background execution and 1-click silent self-updater.
- **Anonymous Status Telemetry, Announcement Banner & Opt-In Remote Help**: Opt-out anonymous online heartbeat, dismissible notice banners, and opt-in PIN/passphrase pairing with strictly allowlisted remote actions logged transparently.
- **Dark-Graphite PySide6 Qt6 UI & Natural 15–60 WPM Flow Waves**: 100% solid opaque desktop dashboard, floating QWERTY Keyboard HUD, mechanical key sound engine, self-healing cursor guard, and system Wake-Lock.

---

## Global Hotkeys

- `F8`: Pause / Resume build or typing session
- `F9` or `Esc`: Emergency stop (releases Shift/modifier keys immediately)

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for full release history.
