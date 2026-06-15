# Facilitator Notes

For anyone running this course — self-paced alone, or with a cohort.

## Who it's for
Working data analysts who know SQL and analytics but are **new to AI coding tools**. The
four technologies (SQL, PySpark, dbt, Power BI) are the *context*; the actual subject is
**how to work with Claude Code well** — delegating, reviewing, verifying, and extending it.

## Shape and timing
Eight core modules (0–7) plus an optional enterprise-bridge lesson (8) and an optional MCP
appendix; roughly 30–75 minutes each, about **6–8 hours** total. It's built to be done over
multiple sittings — one or two lessons per session works well. Suggested splits:

| Sitting | Lessons | Focus |
|---|---|---|
| 1 | 0–1 | Fundamentals: the loop, plan mode, CLAUDE.md/`/init`, `@`, git |
| 2 | 2 | SQL / ad-hoc analysis |
| 3 | 3 | PySpark cleaning |
| 4 | 4 | dbt modeling |
| 5 | 5–6 | Power BI as code; automation |
| 6 | 7 (+ MCP appendix) | Capstone; optionally query the warehouse over MCP |
| 7 | 8 | Conceptual bridge to an enterprise lakehouse stack (no installs) |

Lesson 8 and the MCP appendix are optional and need no new infrastructure — keep them for
learners who'll use this at work.

## Prerequisites checklist (the #1 source of friction)
Get everyone through [`SETUP.md`](../SETUP.md) **before** Lesson 0. The single best
go/no-go signal: the one-command runner prints **`PASS=23`** (and `clean rows: 5682`).
- macOS / Linux / WSL / Git Bash: `bash scripts/run_pipeline.sh`
- Windows PowerShell: `./scripts/run_pipeline.ps1`

If it does, the environment is sound and the rest of the course will run. (The runners
auto-detect `python` vs `python3`, so the common Windows interpreter trap is handled.)

## Per-lesson checkpoints (what "done" looks like)
- **L0** — can start `claude`, ask about the repo, run a command with approval.
- **L1** — used plan mode; edited `CLAUDE.md`; committed via Claude Code.
- **L2** — answered the 7 business questions and *read the SQL* before trusting it.
- **L3** — notebook runs top to bottom; validation passes (~5,682 clean rows, 12 stores);
  can explain `try_to_date` vs `to_date`.
- **L4** — `dim_date` (545 rows) and `fct_customer_monthly` build green, with tests + docs;
  used the command and the skill.
- **L5** — wrote the 4 DAX measures and can explain filter context; edited TMDL and M.
- **L6** — built a working command and a working skill; used a subagent.
- **L7** — end-to-end branch with a tested new model and a verified write-up.
- **L8** (optional) — can articulate, for their own stack, what transfers as-is, what's
  "same idea bigger engine," and what's new.

## Troubleshooting (common issues)
- **Windows: `python3` not found / opens the Microsoft Store.** Windows uses `python`, not
  `python3`. The runners detect this; for manual commands use `python`. If the Store stub
  hijacks things, install Python from python.org (tick "Add to PATH") or disable the
  `python3` app-execution alias in Settings.
- **`duckdb: command not found`.** The bare DuckDB **CLI** is a separate download and isn't
  in `requirements.txt`. Use `python scripts/query.py "select ..."` (no install) or ask
  Claude Code. Install the CLI from duckdb.org only if a learner wants it.
- **Power BI time-intelligence measures don't work / `dim_date` missing from exports.**
  `dim_date` is built in **Lesson 4**. `export_for_powerbi.py` exports it automatically
  *once it exists* and prints a reminder if it doesn't. Sequence Lesson 4 before the
  optional Power BI render in Lesson 5.
- **`dbt deps` fails / 403 from the dbt hub.** This repo installs `dbt_utils` from GitHub
  in `packages.yml`, which avoids the hub. If a learner's network blocks GitHub too, they
  can vendor the package or use a mirror.
- **`initcap`/function-not-found in DuckDB.** DuckDB's function set differs from
  Postgres/Snowflake. Teach learners to paste the error to Claude Code and ask for the
  DuckDB-native equivalent — that *is* the lesson, not a bug to hide.
- **PySpark errors on dates (`CANNOT_PARSE_TIMESTAMP`).** Intentional. Spark 4 runs in
  ANSI mode; the fix is `try_to_date`. It's the centerpiece of Lesson 3's debugging.
- **No Java →** PySpark won't start. See SETUP §4.
- **No Windows / Power BI Desktop.** Lesson 5 is fully doable without it — learners author
  DAX/TMDL/M as code and reason about the model. Only the optional dashboard render needs
  Desktop.
- **Regenerating data.** `python scripts/generate_data.py` is seeded, so everyone's
  numbers match these notes. If someone's numbers drift, have them regenerate and rebuild.

## Cohort adaptations
- **Live workshop:** demo Lessons 0–1 on a shared screen, then let people work 2–7 at
  their own pace with you floating. The checkpoints above make it easy to see who's stuck.
- **Pairs:** one drives the prompts, one reviews the diffs; swap each lesson. Reviewing is
  half the skill, and pairing makes the "verify everything" habit explicit.
- **Shorter session:** Lessons 0, 1, 2, and 4 alone give a solid foundation in ~3 hours.
- **Discussion prompts** that land well: *When did Claude Code get something subtly wrong,
  and how did you catch it? Which task is worth turning into a command or skill back at
  work? Where would you NOT want to hand off to an agent?*

## A note on data and safety
All data is **synthetic**, generated by `scripts/generate_data.py` — no real people. Use
the course to reinforce good habits learners should carry to real data: keep database
connectors **read-only** for analysis, review every change before approving, never paste
secrets or regulated data into prompts, and keep a human approval step before anything
writes to production. The recurring refrains — *plan before acting*, *trust but verify*,
*automate the second time* — are the real takeaways.
