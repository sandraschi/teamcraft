---
created: 2026-12-03T23:44:00+01:00
agent: agy
model: gemini-4
status: done
tags: [teamcraft, rust, handover, craft-biz, portfolio-audit]
pinned_head: e20b070
pinned_dirty: 0
---

## What's happening right now
TeamCraft is at v0.3.1 (published on GitHub Releases 2026-11-13) with a 4-crate pure-Rust workspace (`teamcraft-store`, `teamcraft-core`, `teamcraft-mcp`, `teamcraft-app`), 26 MCP tools, full egui desktop workstation with Craft menu bar + Help suite, AZG working-time engine, Austrian leave/holiday accounting, KV pay-floor check, `candidate.hired` bus drain from hirecraft, and Windows packaging (NSIS setup, portable zip, plain binaries, `.mcpb`, SHA256SUMS). README.md and docs/PRD.md are synced to v0.3.1.

## Last concrete action
- Audited `Cargo.toml` (v0.3.1), `docs/TOOLS.md` (26 tools), `CHANGELOG.md`, `docs/PRD.md`, and GitHub release `v0.3.1`.
- Synced `README.md` and `docs/PRD.md` from v0.3.0 to v0.3.1 in commit `e20b070`.

## Next step
Implement the Mitarbeiterkarte specified in `docs/PRD.md` (2026-11-16 spec with SetupCraft), including the richer `candidate.hired` drain that stores monthly gross and chosen start date.

## Blockers
None.

## Open items from earlier handovers
None (first dated handover in this repository).

## Context the next agent needs
- **Replaces:** Time tracking and leave management parts of Personio / BambooHR / Clockodo for a small Austrian team (AZG section 26 records, trigger-enforced week locks, AZG violation checks, Austrian public holidays, KV minimum pay-floor check).
- **Deliberate boundaries (not missing features):** Not payroll (no Lohnverrechnung, SV/LSt, ELDA, or payslips — those belong to `lohncraft`); sick leave stores day counts only (no health data/reasons enforced in code and schema); no KV tables ship with the app; general AZG rules only.
- **Known honest gaps:** Mitarbeiterkarte not yet built in UI/store; no employee self-service login; no in-place time-entry edit (delete + re-add); CSV timesheet only (no PDF via pdfcraft yet); no Gleitzeit/ARG/KJBG rules; synthetic data only.
- **Cross-app bus:** Emits `capacity.changed` to `taskcraft`; consumes `candidate.hired` from `hirecraft` via `team_drain_inbox`.
