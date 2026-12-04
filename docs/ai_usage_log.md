# AI Usage Log

Jane Street permits AI tools and asks how they were used. We record every significant use here at major milestones
so the final write-up can describe it accurately.

**How to add an entry:** one row per milestone or significant task. Say which tool was used, what it produced, and how
a team member checked it (tests run, review, synthesis results, hardware measurements).

| Date | Area | How AI Was Used | Human Verification |
|------|------|-----------------|--------------------|
| 2026-12-04 | Repo setup | Claude Code (Opus 5.5) inspected the Tiny Tapeout template, filled in `info.yaml` (title, authors, description, `8x4` tiles, 50 MHz clock, provisional pinout) and `docs/info.md`, created three Claude Code subagent definitions in `.claude/agents/`, and created this log. | Metadata/docs validated with Tiny Tapeout's `project_checks` from `tt/`; template cocotb test run locally. Team to review provisional pinout. |
