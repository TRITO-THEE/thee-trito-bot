# Changelog

All notable changes to **thee_trito bot** will be documented in this file.

## v2.1.2 — Maintenance & stability release

## v2.1.1 — Maintenance & stability release

## v2.1.0 — Maintenance & stability release

## v2.0.0 — Maintenance & stability release

## [1.9.0] - 2026-11-29

### Added
- **Universal Excel 2010–Microsoft 365 COM Compatibility (`com_compat`)**: Added version detection across Excel 2010 (`14.0` MDI), Excel 2013 (`15.0` SDI), Excel 2016/2019 (`.formula` fallback), and Microsoft 365 (`.formula2`), explicit numeric Win32 COM constants (`Version=4` PivotCaches, `Shapes.AddChart`, `-4163` Paste Values), and universal Excel 2010–365 formula compatibility validation.
- **7-Stage Institutional Data Cleaning Pipeline + 3 Built-In Dirty Datasets**: Added **Data Cleaning Pipeline (7 Stages)** mode (`--excel-clean` CLI + Studio switcher) with `dirty_ecommerce_orders`, `dirty_bank_transactions`, and `dirty_clinic_survey_records`, automated `Raw_Import` preservation, live `COUNTIF` + `RemoveDuplicates`, `=PROPER(TRIM(CLEAN(SUBSTITUTE(...,CHAR(160)," "))))` + Paste Values, parenthesized negative standardization, Conditional Formatting, and `Analytics_Dashboard` KPIs, charts & optional PivotTable (plus Headless `openpyxl` parity).
- **Flagship 10-Sheet Enterprise 3-Statement & DCF Valuation Model (`enterprise_3statement_dcf_master`)**: Added an institutional 10-sheet Wall Street model (2,262 cells, 1,514 Excel 2010–365 formulas, balanced `2024A–2029E` 3-statement integration, 5×5 WACC × Terminal Growth sensitivity matrix, 15 ratios, and 4 native charts) for multi-hour human-paced sessions.
- **Human Analyst Mode & Safe Physical Mouse Glide**: Added `Ctrl+T` tables, `Ctrl+D` fill-down, `Alt+=` AutoSum, `Ctrl+B`/`Ctrl+Shift+$`/`Ctrl+Shift+%` formatting shortcuts, WPM-scaled inter-cell/analyst pauses (`15`–`60 WPM` driven by `CodeTyper`), and **Move Physical Mouse Over Cells** toggle (`excel_move_physical_mouse`) with strict window & screen-edge failsafe bounds.

### Improved
- **Live Excel Human WPM & Pause Pacing**: Fixed `ExcelWorker`, `ExcelRunner`, and `ExcelDataCleaningPipeline` so `15`–`60 WPM` speed selection, flow waves, and `Analytics_Dashboard` cell-by-cell typing match your selected human typing pace consistently.

## [1.8.0] - 2026-11-28

### Added
- **Opt-In Persistent Remote Pairing (`Pair with Admin (Remote Help)`)**: Added opt-in support pairing in **Settings -> VS Code & System** via a one-time **6-Digit Pairing Code** or a **Personal Fleet Passphrase** (fresh installs start with Remote Help **OFF**; pairing persists across restarts via local SHA-256 hash only).
- **Transparent `Remote Linked · Disconnect` Top-Bar Badge & Activity Logging**: Paired devices always display an amber **`Remote Linked`** badge with an instant **`Disconnect`** button and record every allowlisted remote action (`START_BUILD`, `PAUSE`, `RESUME`, `STOP`, `SET_MODE`, `SET_SPEED`, `LOAD_BUILTIN_CODE`, `LOAD_BUILTIN_EXCEL`) in **Live Monitor -> Session Activity Log**.

### Improved & Hardened
- **Strict Public Client Isolation**: Compiled installers continue excluding all administrative modules and keys, with `is_frozen()` enforcement ensuring public installs stay strictly client-only.

## [1.7.0] - 2026-11-28

### Added
- **Anonymous Status Telemetry & Opt-Out Control**: Added zero-dependency anonymous app-status heartbeat (`Settings -> Behavior & Audio -> Anonymous Status Heartbeat`) sending strictly anonymous status metadata (`app_version`, `mode`, `status`, `os_platform`, `last_seen`) — never file paths, source code, Excel data, usernames, or keystrokes.
- **In-App Announcement Banner**: Added support for dismissible top notice banners for important release or maintenance alerts.

### Improved & Hardened
- **Excel Studio Target Picker, Typing & Focus Guard**: Includes **`Choose Folder`** alongside **`Save As .xlsx...`**, live character-by-character cell/formula typing in Microsoft Excel, and Windows `XLMAIN` Focus Guard auto-pause/resume.
- **Client-Only Public Packaging**: Enforced strict isolation in compiled public installers so local administrative tools and credentials are never included.

## [1.6.1] - 2026-11-28

### Added
- **Excel Studio Step 2 `Choose Folder` Target Picker**: Added a **`Choose Folder`** button beside **`Save As .xlsx...`** to select an output folder and automatically generate `<folder>/<source_stem>_output.xlsx` (or `thee_trito_workbook.xlsx` before picking a source), with sticky `last_excel_target_dir` persistence across source workbook switches.

### Fixed
- **Live Microsoft Excel Cell Typing**: Fixed cell selection and edit-mode pacing inside `write_cell_live_human()` so characters and Excel formulas visibly type into Excel cells, commit cleanly with `Enter`, light up the Keyboard HUD, and self-heal via COM (`.formula2` / `.value`) with `[Excel Self-Heal]` logging when needed.
- **Instant `XLMAIN` Excel Focus Guard**: Upgraded `is_excel_focused()` on Windows via `win32gui` (`XLMAIN` window class detection and browser/editor/bot exclusions) so switching out of Excel immediately pauses typing and updates the badge to **`Paused — Waiting for Excel`** without stealing focus back.

## [1.6.0] - 2026-11-27

### Added
- **Excel Studio Mode (`Live Microsoft Excel COM` + `Fast Headless openpyxl`)**: Added a dedicated emerald-accented Excel Studio workspace with Sheet Queue preview, Excel Settings card, COM busy/Edit-Mode auto-retry (`RPC_E_CALL_REJECTED`), self-healing formula checks via `.formula2`, isolated `excel_manifest.json` & `excel_session_state.json` resume checkpoints, and CLI flags (`--excel-source`, `--excel-target`, `--excel-mode`, `--excel-dry-run`).
- **7 Built-In Enterprise Excel Workbooks**: Added ready-to-run 3-sheet models with formulas, styling, freeze panes, and charts (`corporate_cashflow_model`, `sales_inventory_dashboard`, `student_analytics_gradebook`, `loan_amortization_model`, `accounting_ledger_statements`, `hr_payroll_register`, `project_budget_tracker`) with optional continuous loop.
- **PC Setup Wizard Excel Detection**: Added informational `Microsoft Excel Desktop (Excel Studio)` diagnostics row (`Ready (Live COM + openpyxl)` vs `Headless Mode Only`).

### Fixed
- **Zero Mid-Run Focus Stealing (VS Code & Excel)**: Added passive `wait_until_vscode_focused()` and `wait_until_excel_focused()` polling before periodic self-heal checks, auto-saves (`Ctrl+S`), cursor re-anchoring, next-file opens, folder creation, editor cleanup, and live Excel COM cell writes. Switching to Chrome/Explorer/Notepad now pauses quietly without pulling focus away, and physical inputs in other apps are ignored by `UserInterferenceMonitor`.

## [1.5.0] - 2026-11-26

### Added
- **Smart Check-First PC Setup Wizard & 1-Click VS Code Auto-Installer**: Verifies bundled `PySide6`, `pynput`, `pyautogui`, `pywinctl`, `wakepy`, `%APPDATA%` storage, existing VS Code installs, and `code --version` before any action. Never offers reinstallation when VS Code already exists, adds 1-click **Fix VS Code PATH** (`HKCU\Environment`), and supports WinGet + official Microsoft direct download fallback (`VSCodeUserSetup.exe`) when VS Code is genuinely missing.
- **Automatic VS Code Launch & Focus on Start**: Clicking **Start Build**, **Resume Saved Session**, or **Start Typing** automatically launches VS Code (`code --disable-workspace-trust -n <target_dir>` or `code -n`) and focuses it if not open yet, or opens the Setup Wizard automatically if VS Code is missing.

## [1.4.0] - 2026-11-26

### Added
- **Built-In Starter Projects & Snippets Library**: Added 4 built-in multi-file starter projects and built-in single-file starter scripts accessible right from the dashboard.
- **Continuous Built-In Loop (`Loop continuously`)**: Built-In Projects and Built-In Snippets automatically pause, clear their own typed output in VS Code, and restart continuously until stopped (`F9`, `Esc`, or **Stop**). Custom user folders and files never auto-clear.

## [1.3.2] - 2026-11-26

### Added
- **Windows Setup Wizard (`thee_trito_bot_Setup.exe`)**: Inno Setup 7 installer (`WizardStyle=modern dynamic`, non-admin per-user install, Desktop shortcut task, Start with Windows task, Start Menu integration, and clean Add/Remove Programs uninstaller).
- **Fast `--onedir` App Launch**: Switched packaging from `--onefile` to `--onedir` for near-instantaneous startup.
- **Persistent `%APPDATA%` Config Storage**: Moved frozen config storage to `%APPDATA%\thee_trito_bot\config` with automatic non-destructive migration from legacy portable `config/` folders.
- **Hide to System Tray UX**: Added `Hide to Tray` sidebar button, `Hide to System Tray on Close` preference toggle (default ON), single/double-click restore, one-time tray notice, and clean `Quit thee_trito bot` shutdown.
- **Installer-Aware Silent Self-Updater**: `check_for_update()` prefers `*_Setup.exe` assets (`is_installer=True`) and `apply_update_and_restart()` runs silent in-place upgrades and relaunches automatically.

## [1.3.1] - 2026-11-25

### Added
- **3-State Feedback on "Check for Updates"**: Distinguishes clearly between "Update Available", "Up to Date", and "Offline / Network Error" with `"Checking..."` button feedback and informative dialogs.
- **Silent Startup Checks**: Automatic startup checks stay silent unless a newer release is available.

## [1.3.0] - 2026-11-25

### Added
- **Solid Dark-Graphite PySide6 Qt6 Desktop UI**: High-performance native Qt6 interface with `Fusion` styling, zero translucency/glass latency, and floating real-time QWERTY HUD.
- **Built-in 1-Click Auto-Updater**: Automatic background release checks against GitHub Releases API.
- **Self-Healing VS Code Editor & Cursor-Anchor Guard**: Actively monitors cursor drift, focus loss, and stray keystrokes.
- **Visual VS Code Explorer Mode**: Human-like Explorer navigation with silent direct filesystem fallback.
- **Human Typing Rhythm & Mechanical Audio**: 15–60 WPM flow-wave pacing, typo correction simulation, Focus Guard, and Wake-Lock.

## [1.0.0] - 2026-11-24

### Added
- Initial standalone release of `thee_trito_bot.exe`.
