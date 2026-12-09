# Install

## As a Claude skill
1. Put `SKILL.md` in a folder named `brain-model-memory` and add it as a skill (claude.ai: Settings → Capabilities → Skills → upload; Claude Code: `~/.claude/skills/brain-model-memory/SKILL.md` or `.claude/skills/...` in a project).
2. Tell Claude: "Install the brain-model-memory system in this project." It runs Install steps 1–5 and asks you its questions once.

## By hand (no skill needed)
1. Copy `templates/` into your project root (`CLAUDE.md` + `memory/`).
2. Edit `CLAUDE.md` (≤15 lines) and `memory/_index/rule-index.md` with your own rules.
3. Add one guide per recurring job under `memory/guides/` using `weekly-report.md` as the shape.
4. Point Claude at it: put "Start: memory/_index/memory-list.md → CLAUDE.md → ledger → memory/00_map.md" in your project instructions.

## Scripts (Pro pack)
`python scripts/rule_check.py <ROOT>` and `python scripts/sleep_cleanup.py <ROOT> [--apply]` (Python 3.8+, no dependencies). `<ROOT>` is the folder containing `CLAUDE.md` and `memory/`.
