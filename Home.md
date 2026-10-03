# pytableau Knowledge Base

> **What pandas did for tabular data, pytableau does for Tableau workbooks.**

`pytableau` is the unified Python SDK for Tableau workbook engineering. This wiki is the authoritative reference for accessing and modifying Tableau files programmatically.

---

## Contents

### Project planning
- **[Roadmap](Roadmap)** — Released 3.0 baseline, 30 scoped work items, priorities, dependencies and five current horizons

### Formats & Structure
- **[Tableau File Formats](Tableau-File-Formats)** — `.twb`, `.twbx`, `.hyper`, `.tds` explained
- **[Workbook XML Schema](Workbook-XML-Schema)** — Internal XML structure: datasources, fields, worksheets, dashboards
- **[Visualization XML Reference](Visualization-XML-Reference)** — Marks, encodings, shelves, filters, styles, tooltips, dashboard zones, actions

### Workbook engineering in 3.0
- **[Workbook Engineering v3](Workbook-Engineering-v3)** — Native XML identities, complete patches/assets, compatibility capabilities, journal recovery, exact extract contracts and advanced authoring; rendering acceptance boundary

### Core API
- **[Opening and Inspecting Workbooks](Opening-and-Inspecting-Workbooks)** — `Workbook.open()`, catalog, diff, complexity, lineage
- **[Datasources and Connections](Datasources-and-Connections)** — Connections, fields, parameters, swap, rename
- **[Calculated Fields and Formulas](Calculated-Fields-and-Formulas)** — Tableau formula syntax, AST parser, lint rules
- **[Extract Management](Extract-Management)** — `.hyper` files, create / refresh / upsert, HyperBridge

### Build & Authoring
- **[Build API](Build-API)** — `DatasourceBuilder`, `WorksheetBuilder`, `DashboardBuilder`, `from_spec()`, YAML spec

### Governance & Quality
- **[Governance and Linting](Governance-and-Linting)** — Rules, rulesets, YAML config, `WorkbookIndex`
- **[Transactions and Agent Ergonomics](Transactions-and-Agent-Ergonomics)** — `WorkbookTransaction`, `OperationReceipt`, `describe()`
- **[Testing Plugin](Testing-Plugin)** — pytest assertions, fixtures, CI/CD integration
- **[Fleet Operations](Fleet-Operations)** — `FleetScanner`, `MigrationEngine`, `ComplianceRunner`, `ContractRunner`

### Reference
- **[CLI Reference](CLI-Reference)** — All 30 commands with examples

---

## Quick Start

```bash
pip install pytableau
pip install "pytableau[all]"   # all optional dependencies
```

```python
from pytableau import Workbook

# Open any .twb or .twbx
wb = Workbook.open("sales_dashboard.twbx")

print(wb.version)               # "2024.3"
print(wb.datasources.names)     # ["Sales Data", "Parameters"]
print(wb.worksheets.names)      # ["Revenue by Region", "Trend"]

# Swap to production connections
for ds in wb.datasources:
    ds.swap_connection(server="prod-db.corp.com", dbname="analytics_prod")
wb.save_as("report_prod.twbx")
```

```python
# Build a workbook from scratch — no Tableau Desktop required
from pytableau.build import from_spec
wb = from_spec("workbook_spec.yml")
wb.save_as("output.twbx")
```

---

## Install Extras

| Extra | Installs | Required for |
|---|---|---|
| `pytableau` (core) | `lxml` | Open/save/mutate `.twb` / `.twbx` |
| `[hyper]` | `tableauhyperapi`, `pantab` | `.hyper` extract read/write |
| `[pandas]` | `pandas` | DataFrame ↔ extract bridge |
| `[server]` | `tableauserverclient`, `requests` | Tableau Server/Cloud REST API |
| `[analysis]` | `lark`, `networkx`, `jinja2` | Formula parsing, lineage graphs |
| `[governance]` | `pyyaml` | YAML ruleset loading |
| `[testing]` | `pytest` | pytest plugin + assertions |
| `[all]` | everything | All capabilities |

---

## Version

This wiki documents **pytableau v3.0.0** and the core APIs inherited from 2.x. Python ≥ 3.11 required.
