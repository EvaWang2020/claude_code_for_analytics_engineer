# Appendix — Talk to Your Warehouse over MCP (optional, ~20 min)

Lesson 6 §4 explains **MCP** in the abstract. This optional appendix makes it concrete and
gives you the data-analyst superpower for real: **ask questions in plain language and have
Claude Code answer them straight from a database connection** — pointed, safely and
read-only, at the very `warehouse.duckdb` you built in this course.

No new infrastructure, no cloud account, no big install. It's a satisfying full-circle
moment, and the *exact* habit you'll reuse against a real Snowflake / BigQuery / Databricks
warehouse at work — just with a different connector.

## What you'll need
A tiny launcher called **`uv`** (it runs the MCP server on demand):
```bash
pip install uv         # or:  brew install uv   (macOS)
```
That's it. `uv` works on Windows, macOS, and Linux.

## 1. Add a read-only DuckDB connector
From the repo root, point a DuckDB MCP server at your warehouse. Use the **absolute** path
to `warehouse.duckdb` and keep it **read-only** — this is the safety habit, made real:

**macOS / Linux**
```bash
claude mcp add --scope user duckdb --transport stdio -- \
  uvx mcp-server-motherduck --db-path "$(pwd)/warehouse.duckdb" --read-only
```
**Windows (PowerShell)**
```powershell
claude mcp add --scope user duckdb --transport stdio -- `
  uvx mcp-server-motherduck --db-path "$($PWD.Path)\warehouse.duckdb" --read-only
```
> This uses the open-source MotherDuck DuckDB MCP server (`mcp-server-motherduck`), which
> runs **read-only by default**; we pass `--read-only` to be explicit. Build the warehouse
> first (`bash scripts/run_pipeline.sh`) so the file exists. Setup details for MCP servers
> change over time — if the flags differ, check the server's README, or ask Claude Code:
> *"how do I register a read-only DuckDB MCP server pointed at ./warehouse.duckdb?"*

## 2. Use it
Start Claude Code (`claude`) and confirm the connector is loaded with **`/mcp`**. Now ask
questions in English — Claude Code reaches through the connector to run the SQL itself:
```
using the duckdb connector, what were the top 5 products by revenue last quarter?
```
```
which stores have below-average gross margin %? show the numbers.
```
Notice the difference from `scripts/query.py`: you're no longer writing or running SQL by
hand at all — you're having a conversation with the data, and Claude Code uses the
connector's tools to answer. That's the everyday workflow this whole course is building
toward.

## 3. The safety habit (the real point)
You connected **read-only** on purpose. For analysis work that's exactly right: the agent
can read everything and change nothing. Carry this to work:
- Scope analysis connectors to **read-only**, always.
- Never give an agent production **write** access without a human approval step in front of
  it.
- Be aware that a self-hosted connector still runs on your machine with your local
  permissions — read-only limits the database, not the laptop. Treat connector setup like
  granting any other access.

## 4. Take it to a real warehouse
The only thing that changes at work is the connector. Ask Claude Code:
```
explain how I'd connect Claude Code to our Snowflake (or BigQuery / Databricks)
warehouse over MCP, read-only, and what credentials and scopes to use safely.
```
Same conversation, same verify-everything habit, real data behind it.

## Cleanup
Remove the connector when you're done:
```bash
claude mcp remove duckdb
```

➡️ Back to [Lesson 7 — Capstone](07-capstone.md) · or on to
[Lesson 8 — Taking This to Your Enterprise Stack](08-enterprise-bridge.md)
