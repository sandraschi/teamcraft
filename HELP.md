# TeamCraft Help

## Get Started

TeamCraft records working time and leave for a small Austrian team, checks the
Arbeitszeitgesetz (AZG), compares pay with the KV minimum and shows team capacity. It is **not
payroll**.

### First steps

1. **Start the window** with `start.bat` and press Load demo data to look around.
2. **Add employees** with their code, name, weekly hours and start date.
3. **Record time** on the Time clock (clock in and out), or add a past entry.
4. **Confirm the week** in the Timesheet; confirmed weeks become read-only.
5. **Run the AZG check** and decide open leave requests.

## Functions

- **Employees** with only work-relevant fields (hours, start, KV group, gross).
- **Time clock and time entries**, night shifts, no overlaps.
- **Week confirmation** that locks entries.
- **AZG checks**: 10 h and 12 h days, 60 h weeks, 48 h average over 17 weeks, breaks, 11 h rest.
- **Leave**: vacation, half days, sick days, approvals, balances, adjustments, Austrian holidays.
- **KV check** against your own KV minimum table.
- **Timesheet** per month (AZG section 26 record, CSV) and **capacity** per week.

## Usage (GUI, CLI & MCP)

### In the window

Time clock, Timesheet, Absences, Leave requests, Balances, Capacity, AZG checks and Team.
Ctrl+K opens every command with a form; F1 lists the shortcuts. The table "In the window" below
maps each task to its place.

### CLI

```powershell
teamcraft clock-in JM
teamcraft clock-out JM --break 30
teamcraft azg --from 01.11.2026 --to 30.11.2026
teamcraft leave request JM vacation 21.12.2026 --to 31.12.2026
```

Add `--json` for machine-readable output; `teamcraft <command> --help` lists all options.

### MCP

`teamcraft mcp --allow-path <folder>` serves every command as a tool (`team_clock_in`,
`team_azg_check`, `team_leave_decide`, `team_capacity` and the rest; full list in
`docs/TOOLS.md`). Agent decisions are recorded with the actor `agent`.

## Tips & Tricks

- Confirm each week after checking it; it is the record an inspection will see.
- Run the AZG check monthly, before problems pile up.
- Use `--at` to correct a clock-in time instead of deleting the entry.
- Import your KV table once a year when the new minimums apply.
- Send next week's capacity to TaskCraft when you plan work.

## Common Pitfalls & Safety

- **Not payroll**: no social-security deductions, no payslips, no registrations.
- **Confirmed weeks cannot be changed**; corrections go to the bookkeeper as a note.
- **Time entries are not edited in place**; delete and add again (not in a confirmed week).
- **AZG findings are not fixed automatically**; correct the data and check again.
- **Approving leave over the balance is refused** unless you force it.
- **No sensitive personal data** (SV number, address, bank account, health) is stored, on purpose;
  a sick day is recorded without reason or note.
- **No KV figures ship with the app**; the check is only as good as the table you import.
- **The MCP server only reads the KV file and writes timesheets** in folders allowed with
  `--allow-path`.

## Planned Extensions

From `docs/PRD.md` (as of 2026-12-13):

- The Mitarbeiterkarte (not built): one employee page per person, specified with SetupCraft.
  Founding staff would arrive from SetupCraft, later hires from HireCraft.

## Other Crafts

- **TaskCraft** receives weekly capacity (`capacity --emit`) and shows it in its status.
- **HireCraft** hires (`candidate.hired`) open an employee record when the inbox is drained.
- **SMBCraft** embeds TeamCraft.

## Reference

The task guide that follows was the whole of this file before 2026-12-13 and is kept as it was.

# teamcraft help

Task-oriented guide. Every command also exists as an MCP tool ([docs/TOOLS.md](docs/TOOLS.md)); add `--json` for machine-readable output; `teamcraft <command> --help` lists all options.

teamcraft records working time and leave and checks the Arbeitszeitgesetz. It is **not payroll**.

## In the window

Everything below also works in `teamcraft-app`:

| Task | Where |
|---|---|
| Clock someone in or out | Time clock: the person's card |
| Decide leave | Time clock "Waiting for a decision", or Leave requests: drag the card onto Approved or Rejected |
| Request leave | Absences: click a free working day of that person, or + Leave at the top |
| Monthly record, add an entry, confirm a week, CSV | Timesheet: pick the employee and month |
| Who is away when | Absences calendar (filled = approved, outline = requested, letter = kind, ½ = half day) |
| Leave left this year, adjustments | Balances |
| Hours available next week, send to taskcraft | Capacity |
| AZG findings, run a check | AZG checks |
| Employees, KV table and check | Team |
| Anything else | Ctrl+K: every command with a form |

In the running month the timesheet shows target and balance up to today; past months show the whole month.

The menu bar has the same actions, for the selected employee: **Insert** (clock in or out Ctrl+Shift+C, add a time entry Ctrl+Shift+T, request leave Ctrl+Shift+L, add an employee Ctrl+N), **Modify** (edit employee, delete a time entry, decide a leave request, confirm a week, adjust a balance), **Commands** (AZG scan for this month Ctrl+Shift+A, KV check, send capacity to taskcraft, vacation balances, findings, holidays, status), and in **File** KV import (Ctrl+O) and timesheet CSV export (Ctrl+E). Time entries are not edited in place: delete and add again (not possible in a confirmed week).

Keys: F1 lists every shortcut (Help > Keyboard Shortcuts). Ctrl+K commands, Ctrl+mouse wheel or Ctrl +/- zoom, Ctrl+0 reset zoom, F5 reload, Esc closes a dialog. Theme, language, zoom, panel layout and recent databases are remembered in `ui.json` next to the database.

## People

```powershell
teamcraft employee add JM "Joe Mocky" --hours 40 --start 01.04.2023 --kv "IT-KV" --group ST1 --gross "3.400,00"
teamcraft employee add AM "Anna Mockova" --hours "20" --start 15.09.2026
teamcraft employee list
teamcraft employee update AM --hours "25" --gross "1.450,00"
teamcraft employee update AM --inactive
```

Only work-relevant fields exist. There is no field for SV number, address, bank account or health data, on purpose.

## Recording time

```powershell
teamcraft clock-in JM                       # now; --at "2026-11-09 08:00" to correct
teamcraft clock-out JM --break 30
teamcraft time add JM --date 05.11.2026 --start 08:00 --end 16:30 --break 30
teamcraft time add JM --date 05.11.2026 --start 22:00 --end 06:00 --break 30   # night shift into the next day
teamcraft time list --from 01.11.2026 --to 30.11.2026 --employee JM
teamcraft time delete 17                    # only in weeks that are not confirmed
```

Entries cannot overlap and one person can have only one open (clocked-in) entry.

## Confirming a week

```powershell
teamcraft confirm JM 2026-W45
```

After confirmation the week's entries are read-only (enforced twice: in code and by the database). Corrections in a confirmed week need a note to the bookkeeper, not an edit.

## Working-time law (AZG)

```powershell
teamcraft azg --from 01.11.2026 --to 30.11.2026
teamcraft violations
teamcraft violations --all                  # including cleared ones
```

Checked: more than 10 h a day (warning: needs an overtime arrangement), more than 12 h a day, more than 60 h a week, more than 48 h average over 17 weeks, less than 30 min break above 6 h (gaps of 10 min or more count as break), less than 11 h rest between days. Findings are recorded with minutes over or short. Nothing is corrected automatically; when the data is fixed, the next check marks the finding cleared and keeps it in the history.

## Leave

```powershell
teamcraft leave request JM vacation 21.12.2026 --to 31.12.2026
teamcraft leave request JM vacation 13.11.2026 --half
teamcraft leave request AM sick 06.11.2026          # recorded at once; no reason, no note
teamcraft leave list --status requested
teamcraft leave approve 3                           # refused if it overdraws the balance; --force allows it
teamcraft leave reject 4
teamcraft leave balance --year 2026
teamcraft leave adjust JM 2026 "3" --reason "Übertrag aus 2025"
teamcraft holidays 2027
```

Days are counted Monday to Friday minus the 13 Austrian public holidays. Vacation requests stay inside one calendar year. In the start year the entitlement is pro rata by month.

## Pay check against the KV

Import your own KV minimum table (no figures ship with the app):

```text
kv;group;valid_from;monthly_min;weekly_hours
IT-KV;ST1;01.01.2026;2.450,00;38,5
```

```powershell
teamcraft kv import D:\Temp\kv-2026.csv
teamcraft kv check --date 09.11.2026
```

The minimum is pro rata to each person's weekly hours.

## Timesheet and capacity

```powershell
teamcraft timesheet JM 2026-11 --out D:\Temp\jm-2026-11.csv   # AZG section 26 record, opens in Excel
teamcraft capacity 2026-W46
teamcraft capacity 2026-W46 --emit                            # tells taskcraft (shown in taskcraft status)
```

## Troubleshooting

- **"week is confirmed and locked"**: the entry lies in a confirmed week; that is the point of confirming.
- **"overlaps entry 12"**: check `time list` for that day; delete or correct the other entry first.
- **"range contains no working days"**: the leave falls on a weekend or a public holiday.
- **MCP cannot read the KV file or write the timesheet**: start the server with `--allow-path <folder>`.
