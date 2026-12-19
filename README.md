<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/opa-logo-dark.svg">
  <img src="img/opa-logo-light.svg" alt="OPA-PA" width="260">
</picture>

# OPA-PA: performance analyzer for Oracle and PostgreSQL

**OPA-PA** is a free desktop performance analyzer for **Oracle Database 11.2+** and **PostgreSQL 13+**, for DBAs and
developers: live activity dashboards, drill-down from a spike to the session, the SQL and its plan, local session
history where the database has none, and an AI assistant that reads the same data you do. Every view is a plain SQL
script you can read, change and share.

**Free, and it stays free.** Windows, macOS and Linux. Unpack and run: Java is included, no Oracle Client, no
administrator rights.

[Download](https://opa-pa.com/#download) · [Documentation](https://opa-pa.com/docs/) ·
[Report a bug](../../issues/new/choose) · [Discussions](../../discussions) · [opa-pa.com](https://opa-pa.com)

> This repository holds releases, release notes and your feedback. The application's source code is not public.

![Top Activity dashboard: average active sessions by wait class over the last hour, with the top SQL for the selected period below](img/01-dashboard.png)

## What it does

- **Live activity, then drill down.** Top Activity, system load, sessions, waits and SQL. Select a period on a chart
  and the tables follow; double-click a row to open the SQL, its plan, the session or the object.
- **History without add-ons.** Where the database keeps no activity history (PostgreSQL without an extension, Oracle
  Standard Edition) or it is licensed separately (Oracle Diagnostics Pack), OPA-PA samples active sessions every second
  into a local file. Export an incident's hour and a colleague opens it offline.
- **Scripts are the UI.** Catalog, tables, charts, dashboards, actions and navigation come from SQL files with a short
  YAML header. Add your own next to the built-in packs; nothing to compile.
- **Your old scripts, converted.** Give your AI assistant the OPA-PA skill file
  ([SKILL.md](https://opa-pa.com/docs/en/ai-skill/)) or upload SQL*Plus and psql scripts to [app.opa-pa.com](https://app.opa-pa.com):
  they come back as scripts with their own tables, charts and drill-downs.
- **AI assistant and MCP.** Ask about what you see in a view with Anthropic, OpenAI, an OpenAI-compatible server or a
  local Ollama; a data policy (local only, redacted, full) decides what may leave your computer. An MCP server lets
  other AI tools use OPA-PA's scripts.
- **Safe by design.** Values always go as bind variables; actions such as *Kill session* show the exact statement and
  ask for confirmation; scripts that need a paid Oracle option stay hidden until you confirm the licence.
- **Native clients and a worksheet.** Run SQL in the built-in worksheet, or open SQL*Plus, SQLcl or psql already
  logged on to the same connection.

| | |
|---|---|
| ![System Load dashboard: DB time, DB CPU and host CPU over the last hour, top wait events below](img/14-system-load.png) | ![AWR Activity dashboard: a week of activity by wait class with a selected period](img/16-awr-activity.png) |
| ![Blocking sessions shown as a tree: each blocker with its waiters under it](img/blocking-tree.png) | ![AI assistant answering a question about the current view](img/ai-chat.png) |

## Download

| System | Archive |
|---|---|
| Windows x64 | [OPA-windows-x64.zip](https://opa-pa.com/download/OPA-windows-x64.zip) |
| macOS 11+, Apple silicon | [OPA-macos-arm64.zip](https://opa-pa.com/download/OPA-macos-arm64.zip) |
| macOS 11+, Intel | [OPA-macos-x64.zip](https://opa-pa.com/download/OPA-macos-x64.zip) |
| Linux x64 | [OPA-linux-x64.tar.gz](https://opa-pa.com/download/OPA-linux-x64.tar.gz) |

The links always point to the latest build. Each [release](../../releases) lists its SHA-256 checksums.

**First start.** The builds are not code-signed yet. On Windows, if SmartScreen says *Windows protected your PC*,
click *More info*, then *Run anyway*. On macOS, open it once, then *System Settings → Privacy & Security → Open
Anyway*. Details for every system: [Getting started](https://opa-pa.com/docs/en/getting-started/).

To look around without a database, start it with `--mock` (for example `OPA.exe --mock`).

## Feedback

- **Bugs and ideas:** [open an issue](../../issues/new/choose). Please remove anything confidential (host names,
  user names, real SQL text or data) from logs and screenshots first.
- **Questions, scripts you would like to see, how you use it:** [Discussions](../../discussions).
- **By e-mail:** beta@opa-pa.com, or *Help → Send feedback…* in the application.

## Partners and sponsors

OPA-PA is developed independently. Paid licences, sponsorship and partnerships only add capabilities (extra script
packs, own branding, features for a partner's customers, priority help); they never take anything away from the free
version. Strategic partners, founding partners and gold sponsors: sponsors@opa-pa.com,
[details on the site](https://opa-pa.com/#partners).

---

Oracle is a registered trademark of Oracle and/or its affiliates. PostgreSQL is a registered trademark of the
PostgreSQL Community Association. OPA-PA is not affiliated with either. Author: Irina Malakshinova.
