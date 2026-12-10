# brain-model-memory

**A memory and instruction system for Claude (or any LLM agent) modeled on how a human brain works.**
Read less every session, stop rule copies from drifting apart, and let unused notes fade instead of piling up.

## Watch (82 seconds)
[▶ Watch the 82-second overview](https://github.com/jjj01302/brain-model-memory/blob/main/media/brain-model-memory-promo-82s.mp4) (open the file page and press Play, or download it)

- Read less each session: only the core (≤15 lines) is loaded every time.
- One original per rule, version-tagged copies, so rules stop drifting apart.
- A weekly "sleep cleanup" promotes what is used and lets unused notes fade. Nothing is deleted without a report first.

**Free (this repo):** the full skill, templates and guides, MIT licensed.
**Pro pack:** helper scripts (rule check, weekly cleanup) and extra references, as a one-time download: [Brain-Model Memory Pro on Capafy](https://capafy.ai/agent/2297144321).

## The problem
Long-running agent projects accumulate notes, rules and guides. Sooner or later: the agent re-reads everything every time, the same rule says three different things in three files, and nobody dares delete anything.

## The idea
| Tier | Brain analogy | Read |
|---|---|---|
| 1 Core (≤15 lines) | working memory | every session |
| 2 Map | attention gate | every session |
| 3 Index (rule originals, doc list) | | when looking something up |
| 4 Daily guides | habit | when doing that job |
| 5 Ledger / usage log | | start & end of a job |
| 6 Recent mistakes | hippocampus | when stuck |
| 7 Details | cortex | when a guide points there |
| 8 Archive | long-term store | rarely |

Plus: one original per shared rule (copies carry a version tag), a fixed shape for guides (steps → failure table → "when done → next"), retry/stuck handling, a ledger, and a **weekly "sleep cleanup"** that tallies usage, promotes what is read often, demotes what isn't, and proposes (never silently performs) deletion.

## What's inside
- `SKILL.md` — the full system as a Claude skill
- `templates/` — empty starter tree (CLAUDE.md, map, rule index, memory list, guide example, ledger…)
- `INSTALL.md`
- Pro pack (separate): `rule_check.py` + `sleep_cleanup.py` automation, more templates

## Quick start
See [INSTALL.md](INSTALL.md). Short version: add the skill, then tell Claude *"Install the brain-model-memory system in this project."*

## Honest notes
- Built from real use in a long-running multi-agent content project. No benchmark is claimed; the benefits (shorter session start, no rule drift) depend on your setup.
- It adds process. For a tiny project a single CLAUDE.md is enough.
- Deletion is never automatic: the system proposes, a human approves.

## License
MIT. Contributions welcome.
