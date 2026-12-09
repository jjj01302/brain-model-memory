---
name: brain-model-memory
description: Manage a project's memory and instruction docs like a human brain in 8 tiers (core, map, index, daily guides, ledger, mistakes, details, archive). Use to set up, run, or clean up a memory/instruction system for Claude, to stop rule copies from drifting, and to run a weekly "sleep cleanup".
---

# Brain-model memory system

A person does not recall everything every time: a few things sit in working memory, familiar jobs run on habit, and sleep consolidates the day. This skill manages memory/instruction docs the same way. Goals: read less each session, keep one rule from drifting across many docs, lose nothing important while tidying away what is unused.
If the project's own instructions give more detailed procedures, they win over this skill.

## 1. Eight tiers (go down only as far as needed)
| Tier | Brain analogy | Content | Read when |
|---|---|---|---|
| ①Core | working memory | rule numbers, ⚠ list, pointers; ≤15 lines | every session |
| ②Map | attention gate | job → which ④ guide | every session |
| ③Index | | rule-index.md (rule originals), memory-list.md (where every doc is + usage) | looking up rules/docs |
| ④Daily guides | habit | one doc is enough to finish the job | doing that job |
| ⑤Ledger | | ledger.md, usage-log.md | start and end of a job |
| ⑥Mistakes | hippocampus | incidents of the last 4 work weeks only | when stuck, at cleanup |
| ⑦Details | cortex | linked with [[links]]; lessons.md | when a ④ points there |
| ⑧Archive | long-term store | backups, old logs | only on request or if ⑦ lacks it |

- Every doc starts with 1–2 lines: tier · when to read · up/down/related links · protected or not.
- Periods count "work days" (≥1 job that day) and "work weeks", so holidays don't erase memory. Only the sleep-cleanup cadence uses calendar days (7).

## 2. Waking up (every session)
1. Read the top of `_index/memory-list.md`. "Install complete: date" → go on. "Install step: n/5" → continue from step n+1. File missing → start Install step 1 and tell the user in one line.
2. Read ① Core.
3. Check the ledger for in-progress / on-hold / waiting-approval rows and filled return_to cells.
4. If "Last sleep cleanup" is more than 7 calendar days ago, run sleep cleanup once (even if several weeks were missed).
5. Go to ② and today's job.

## 3. Protection and deletion
- Before editing a doc, copy the original to `_archive/backups/<date>_<time>_<name>` (append `_2` on clash). Append-only docs (ledger, usage-log, mistakes, rule-change-log) need no copy.
- Deleting happens ONLY in sleep cleanup ("forgetting").
- Protected (never demoted/deleted): ⚠ risk rules (money, deletion, publishing, external sending; max 7, listed by number in ①), ①, ②, rule-index, memory-list, ledger, usage-log, lessons.md, rule-change-log, forgotten list, files cited as a rule's "basis", anything the user marks "keep", anything marked "seasonal" (used a few times a year), and files linked from protected docs.
- ④ guides are never moved or deleted automatically. Even a guide the user archived needs explicit approval before deletion.

## 4. Rule original vs copies
- Shared rules (used in 2+ docs) have ONE original in `_index/rule-index.md`, one rule per line:
  `R-07 v1 | text | date | copied in: doc, doc | ⚠ or - | basis: link or "unknown"`
- ① holds numbers only ("〔see R-07〕"). Copies end with `〔R-07 v1〕` and match the index sentence character for character. Single-doc rules end with `〔unique〕`.
- If docs disagree, the index wins.
- Changing a rule (all five or it is "incomplete"):
  1. rule-change-log: `date | R-07 | old line → new line`
  2. Replace the index line, version +1, update basis
  3. Replace every copy (no appended notes like "current standard is…")
  4. Search everything except ⑥/⑧ for the old tag/value: 0 hits
  5. One line in ⑥

## 5. Shape of a ④ daily guide
```
Top 1–2 lines: ④ · when to read · up(②) / down(⑦) / side links
[Before you start]  ≤3 lines (tools/skills for this job go here)
[Steps]             ≤10 steps, unique rules marked 〔unique〕
[Common rules used] ≤12 lines (more → ask whether to split)
[If it fails]       table: situation | do | next
   must include: review failed / tool or credit shortage / material missing / waiting approval / unknown error
[Stuck → go up]     "rule conflict, job not in guides, or a ⚠ action → follow section 6"
[When done → next]  always LAST; a condition countable from the ledger
```
Example condition: "4+ done reports with empty batch, Friday → monthly summary; otherwise → stop."

## 6. Failure and being stuck
- Same cause: max 3 tries (first + 2 retries); note "retry 1/2" in the ledger.
- Credit/tool shortage → on-hold; waiting approval → waiting-approval. Report, don't retry.
- 3 failures → on-hold + reason, report, stop. When unblocked, resume from the last return_to entry (or step 1).
- Stuck (rule conflict, job not in guides, ⚠ action without approval): push "where I am" onto return_to, climb ③ → ② → ①. If found, do it and return (⚠ still needs approval). If ① has nothing: set waiting-approval, ask the user, stop, and log "missing guide | situation" in ⑥.
- A unique rule colliding with a shared rule → ask the user immediately.

## 7. Ledger and records
- `ledger.md` row: `id | kind | status | batch | date | return_to | notes`. Status: in-progress / review-failed / done / published / waiting-approval / on-hold. Re-read just before writing and edit only your own row.
- Calling another guide: pass the id, push "guide/step" onto return_to ("shorts/3 > image-sourcing/2"), pop the last one when done.
- At the end of a job write at most 3 lines: ledger update + one usage-log line (`date | guide | docs opened, excluding ①②`) + one "surprise" line in ⑥ only if score moves ±10 or cost/time differs ±50%.
- Jobs not on the map are logged too. Reads during cleanup don't count as usage.

## 8. Auto-fix scope
- May fix itself: copy sentence/tag drift, stale tags, appended notes, missing "copied in" entries, broken links (when the new location is in memory-list). Only if the index line equals the last "new line" in rule-change-log AND ≥2 copies agree with the index AND exactly one differs. Otherwise propose only.
- Needs approval: rule content change/new/removal, editing ①, anything ⚠, deletion, anything with 0 or 2+ right answers.
- Safeguards: back up first → log "auto-fix | file | before→after" in ⑥ → re-check. Same spot wrong twice → stop and report.

## 9. Sleep cleanup (weekly; promotion/demotion/forgetting happen only here)
1. **Check & auto-fix** — index vs copies; search (excluding ⑥⑧) for stale tags/values/appended notes/unlisted copies/broken links; ledger rows stuck >7 work days.
2. **Usage tally** — compare ledger dates with usage-log (missing lines count as used); update each memory-list row `doc | tier | last used | uses in last 4 work weeks (4 cells) | protection`; move tallied usage-log lines to `_archive/usage-log_YYYYMM.md`.
3. **Placement** (one tier at a time, protected excluded) — promote: content read 3+ times in 4 work weeks from ⑦/⑧ → 1-line summary + link in the ④ steps or ③ (if ① passes 15 lines, ask what to drop). Demote: ⑤/⑦ docs unread for 8 work weeks → ⑧, leave "→ _archive/name" in the list. A ④ unused for 8 work weeks → ask: keep / mark seasonal / archive. Used again → restore.
4. **Hippocampus** — ⑥ incidents older than 4 work weeks → one line in lessons.md (`kind | count | countermeasure`), original line to `_archive/mistakes_YYYYMM.md`. Same mistake 2–3 times → propose a new rule (⚠-related: even once).
5. **Ledger tidy** — finished rows older than 30 work days → `_archive/ledger_YYYYMM.md`.
6. **Forgetting** — candidates: ⑧ files unused 150+ work days (backups count from the date in the filename), excluding protected and linked files. Show them in this report; delete only at the NEXT cleanup after re-checking and approval. Before deleting, log `name | one-line summary | last used | deleted on` in `_archive/forgotten-YYYY.md` (backups: one line per month). Then change "→ _archive/name" in the list to "→ forgotten-YYYY: name".
7. Stamp "Last sleep cleanup: date" and report in ≤5 lines: auto-fixes / promotions·demotions / deletion candidates / proposed rules / decisions needed.

If the project has a cleanup script (see `paid/scripts/sleep_cleanup.py`), run it in review mode first, then apply.

## 10. Install (once; update "Install step: n/5" at the top of memory-list after each step)
1. Create `_index/memory-list.md` with a single line "Install step: 1/5". Read existing docs/instructions, then ask the user ONCE: conflicting rule values / ⚠ candidates (≤7) / seasonal jobs / docs to keep forever. Until answered, do not put conflicting rules in the index; leave old lines untouched.
2. Back up every doc you will change into `_archive/backups`.
3. Create rule-index.md and rule-change-log.md (basis: link backups/details, else "unknown"); cut ① to ≤15 lines (moved lines go to ③/⑦).
4. Convert guides to the section-5 shape; create ledger and usage-log; fill memory-list with every doc (unknown last-used = today).
5. Run sleep cleanup once (forgetting = candidates report only). Set the top line to "Install complete: date" and report.

## Reporting
Short bullets. Put anything the user must decide at the very end.
