# Lesson 8 — Taking This to Your Enterprise Stack

⏱️ ~30 min · **Reading + conversation, no installs.** This lesson is a map, not a lab.

## Why this lesson exists
This course runs entirely on your laptop — DuckDB, local Spark, CSV files — on purpose, so
you could learn the **Claude Code workflow** without standing up infrastructure. But your
real job probably looks like a **medallion / lakehouse** stack: data lands in cloud storage
(bronze), gets cleaned (silver), gets modeled (gold), and is served to BI — orchestrated,
governed, and tested in CI.

The good news: the *thinking* you practiced transfers almost completely. The honest news:
some of what you'd do at enterprise scale wasn't in scope here. This lesson is the bridge —
what maps directly, what's "same idea, bigger engine," and what's genuinely new. Use it to
know what you already have and what to go learn next.

## What transfers 100% (the actual subject of this course)
None of these depend on DuckDB or local Spark — they're how you work with Claude Code
anywhere:
- **Plan-mode-first**, review every diff, **trust but verify** every result.
- **CLAUDE.md + skills + commands** to encode your team's conventions (and `/init` to
  bootstrap them in a new repo).
- **`@`-mentioning** the exact model/file you mean; `/clear` between tasks.
- **Read-only MCP connectors** to query a real warehouse conversationally, with a human in
  front of anything that writes.
- The debugging reflex: **paste the error, state what you expected**, ask for the
  dialect-native fix.

## Stage-by-stage: local toy → enterprise equivalent

**Ad-hoc SQL — DuckDB → Snowflake / BigQuery / Databricks SQL.**
~95% portable. The dialect shifts (functions, types), but the workflow is identical: let
Claude Code learn the schema, describe the question, read the SQL it writes, verify. When a
function doesn't exist in the new engine, you already know the move — paste the error, ask
for the equivalent (you did exactly this with DuckDB's missing `initcap` in Lesson 4's
neighborhood, and with Spark's ANSI dates in Lesson 3).

**Cleaning — local PySpark `local[*]` → distributed Spark on a cluster.**
The DataFrame API, `try_to_date`, dedupe, validation — all identical. What's *not* here:
distributed reality (partitioning, shuffles, broadcast joins, skew, cluster sizing) and
ingestion at scale (Auto Loader, streaming, Kafka/Event Hubs, nested JSON/Avro). Your
cleaning *logic* ports; the performance tuning is the new skill. Ask Claude Code to explain
a physical plan or a shuffle when you get there.

**Modeling — dbt on DuckDB → dbt on Snowflake/Databricks.**
This is the closest match — **dbt is ~95% adapter-independent.** Your staging/marts layering,
`ref()`, tests, docs, and conventions are exactly what you'd write in production. Two things
to add at scale:
- **Incremental models & snapshots (SCD2).** Here every model is a `view`/`table` rebuilt
  from scratch. Enterprise gold tables are often **incremental** (process only new rows) and
  history is tracked with **snapshots**. Same dbt, new materializations — ask Claude Code to
  convert a model to incremental and explain the trade-offs.
- **The warehouse is real**, so storage format matters: **Delta / Iceberg** bring ACID,
  `MERGE`/upsert, time travel, and schema evolution that DuckDB files don't.

**Serving — Power BI Import-from-CSV → DirectQuery + governance.**
Your DAX, TMDL, and star-schema thinking port directly. At enterprise scale you'd often use
**DirectQuery** (queries hit the warehouse live instead of importing a CSV) and **row-level
security (RLS)** so a regional manager only sees their region. Same model files Claude Code
edits — ask it to add an RLS role or reason about Import vs DirectQuery trade-offs.

**Orchestration & CI/CD — `run_pipeline.sh` + hooks → Airflow/Workflows + Slim CI.**
You saw the seeds: `run_pipeline.sh` sequences Spark → dbt → serve (that's a DAG by hand),
and the Lesson 6 hook that runs `dbt build` on save is a local CI check. At work this becomes
an orchestrator (Airflow, Databricks Workflows, dbt Cloud) running on a schedule, **`dbt build`
on pull requests**, dev/staging/prod environments, and secrets management. The
`state:modified+` selector from the capstone stretch goal is the heart of **Slim CI** —
rebuild only what changed against a stored manifest.

**Governance — none here → Unity Catalog / catalog + lineage.**
Local files have no access control. Enterprise lakehouses add a catalog (e.g. Unity Catalog)
for permissions, lineage, and auditing. New territory, but your **read-only-connector**
instinct is the right starting posture.

## Do it: make your own bridge
Open Claude Code in this repo and have a real conversation — this is the most valuable 15
minutes in the lesson:
```
I work on a [Databricks/Snowflake + dbt + Power BI] stack. Compare it to this
local project stage by stage, and tell me which of my skills here transfer directly
and which three things I should learn next for my environment.
```
```
take fct_daily_sales and explain how I'd make it an incremental dbt model on
[your warehouse], and what could go wrong.
```

## ✅ Checkpoint
You can say, for your own stack, which parts of this course transfer as-is, which are "same
idea bigger engine," and which are genuinely new — and you know how to ask Claude Code to
close each gap.

## 🛠️ Technique spotlight: *the workflow is the moat*
Engines, formats, and orchestrators will keep changing. The durable skill isn't DuckDB or
Spark or Power BI — it's the **way of working**: describe the goal, plan before acting,
verify everything, encode conventions once, keep a human on anything that writes. That
transfers to whatever your company runs next.

---

You've now gone from new-to-AI-tools to running a full analytics workflow with Claude Code —
and you know how to carry it into a real enterprise stack. That's the whole course. 🎉
