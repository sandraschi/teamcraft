# TeamCraft v0.4.1

**Pre-release**, because the README has no Implemented / Partial / Planned feature matrix yet.

## New in 0.4.1

- Fixed: The programs start on a Windows without the Visual C++ runtime. Before, they needed `VCRUNTIME140.dll` and did not start on a fresh Windows.
- Fixed: No black console window beside the app.
- Shared window library updated to craft-biz v0.3.13: clickable groups in the side bar, warning and error text that is readable on every skin, and AI keys kept in the system credential store instead of a plain text file.
- Fixed: Copy and paste work with other programs, web links open in the browser, and languages such as Japanese and Chinese show up properly.

## New in 0.4.0

- Window: eleven skins, and a tabbed Help Center with readable tables and links (craft-biz v0.3.7).
- MIT and Apache-2.0 licence files; the source builds from a fresh clone, without a craft-biz checkout beside it.
- Installer: asks you to close a running app before installing or uninstalling.

## Downloads (Windows x64)

- `teamcraft-0.4.1-setup.exe`: installer for your user account, no admin rights needed.
- `teamcraft-app.exe`: the desktop window.
- `teamcraft.exe`: command line and MCP server.
- `teamcraft-v0.4.1.mcpb`: extension for Claude Desktop.
- `teamcraft-0.4.1-windows-x64-portable.zip`: the same programs in one folder.
- `SHA256SUMS.txt`: checksums.

The files are not code-signed. If Windows SmartScreen warns, choose More info > Run anyway.

---

Earlier releases:

# teamcraft v0.3.1

Working time and leave for a small Austrian team, with Arbeitszeitgesetz checks. Not payroll. Local, one SQLite file. Windows x64.

## Downloads

- `teamcraft-app.exe`: the desktop window.
- `teamcraft.exe`: CLI and MCP server (`teamcraft mcp --allow-path <dir>`).
- `teamcraft-0.3.1-setup.exe`: per-user installer for both (no admin rights). Your records stay in `%LOCALAPPDATA%\teamcraft`.
- `teamcraft-v0.3.1.mcpb`: MCP bundle.

## What is new since 0.3.0

- A `candidate.hired` event from hirecraft opens one employee and does not copy a wage.

## What is new since 0.1.1

- Desktop window on the shared suite frame: time clock, AZG section 26 timesheet with target and balance, team absence calendar, leave request board, balances, capacity, AZG findings, team and KV check.
- Menu bar: Insert (clock in/out, time entry, leave, employee), Modify (employee, delete entry, decide leave, confirm week, adjust balance), Commands (AZG scan, KV check, capacity to taskcraft, vacation balances), plus the Help suite (shortcuts F1, docs, licenses, about).
- Every tool reachable from the window, CLI and MCP (25 tools).

Synthetic demo data only (`teamcraft demo-seed`). Rules are the general AZG and were not reviewed by a labour lawyer. See HELP.md and docs/PRD.md.