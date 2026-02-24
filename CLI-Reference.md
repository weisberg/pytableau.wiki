# CLI Reference

`pytableau` ships a 30-command CLI powered by [tooli](https://github.com/brianlwb/tooli). All commands output structured JSON, making them suitable for scripting, CI/CD, and AI agent tool calls.

---

## Install

```bash
pip install "pytableau[cli]"
```

---

## Global flags

| Flag | Description |
|---|---|
| `--help` | Show help for a command |
| `--dry-run` | Preview changes without writing (on supported commands) |

---

## Inspection commands

### inspect

Inspect a workbook and return structured metadata.

```bash
pytableau inspect report.twbx
```

Output:
```json
{
  "path": "report.twbx",
  "version": "2024.3.0",
  "source_platform": "win",
  "datasource_count": 2,
  "datasources": ["Sales Data", "Parameters"],
  "worksheet_count": 5,
  "worksheets": ["Revenue by Region", "Trend", "Top 10", "Detail", "Summary"],
  "dashboard_count": 2,
  "dashboards": ["Executive Summary", "Detail View"]
}
```

### validate

Validate workbook XML against the Tableau schema.

```bash
pytableau validate report.twbx
```

### catalog

List all datasources, fields, and connections.

```bash
pytableau catalog report.twbx
```

### lineage

Show field dependency graph (which calculated fields reference which fields).

```bash
pytableau lineage report.twbx
```

### report

Generate a full inspection report.

```bash
pytableau report report.twbx
```

### complexity

Score the workbook's complexity and return a letter grade.

```bash
pytableau complexity report.twbx
```

Output:
```json
{
  "grade": "B",
  "total_score": 87,
  "breakdown": {
    "datasources": 10,
    "worksheets": 25,
    "calculations": 30,
    "dashboards": 15,
    "parameters": 7
  }
}
```

### diff

Compare two workbooks and show what changed.

```bash
pytableau diff report_dev.twbx report_prod.twbx
```

### to-json

Export the workbook XML as canonical JSON.

```bash
pytableau to-json report.twbx
pytableau to-json report.twbx > workbook.json
```

---

## Mutation commands

### swap-connection

Update connection attributes (server, dbname, username, etc.):

```bash
pytableau swap-connection report.twbx \
    --datasource "Sales Data" \
    --server prod-db.corp.com \
    --dbname analytics_prod

# Dry run — shows what would change
pytableau swap-connection report.twbx \
    --datasource "Sales Data" \
    --server prod-db.corp.com \
    --dry-run
```

### rename-field

Rename a field within a datasource:

```bash
pytableau rename-field report.twb \
    --datasource "Sales Data" \
    --from "Old Revenue" \
    --to "Revenue"

# Dry run
pytableau rename-field report.twb \
    --datasource "Sales Data" \
    --from "Old Revenue" \
    --to "Revenue" \
    --dry-run
```

### auto-fix

Automatically apply safe XML fixes:

```bash
pytableau auto-fix report.twbx

# Dry run — show which fixes would be applied
pytableau auto-fix report.twbx --dry-run
```

### patch

Apply a diff patch file to a workbook:

```bash
pytableau patch report.twbx changes.patch
pytableau patch report.twbx changes.patch --dry-run
```

### git-clean

Strip volatile XML attributes (timestamps, build IDs) to produce a clean diff-friendly workbook:

```bash
pytableau git-clean report.twbx
pytableau git-clean report.twbx --dry-run
```

### version-migrate

Update the workbook's `source-build` version attribute:

```bash
pytableau version-migrate report.twbx --target 2024.3
pytableau version-migrate report.twbx --target 2024.3 --dry-run
```

### merge

Merge datasources from one workbook into another:

```bash
pytableau merge base.twbx addon.twbx --output merged.twbx
```

### promote

Promote a workbook from dev to prod by applying an environment configuration:

```bash
pytableau promote report_dev.twbx \
    --env environments.json \
    --target production \
    --output report_prod.twbx

pytableau promote report_dev.twbx \
    --env environments.json \
    --target production \
    --dry-run
```

---

## Calculation commands

### formula-lint

Lint all calculated fields in a workbook:

```bash
pytableau formula-lint report.twbx

# Only show errors
pytableau formula-lint report.twbx --severity error
```

### formula-parse

Parse a formula string and show the AST:

```bash
pytableau formula-parse "SUM([Revenue]) / IIF(SUM([Units]) = 0, NULL, SUM([Units]))"
```

---

## Template commands

### template-list

List all available built-in templates:

```bash
pytableau template-list
```

Output:
```json
[
  {"name": "bar_chart", "description": "Simple bar chart"},
  {"name": "line_chart", "description": "Line chart over time"},
  {"name": "scatter_plot", "description": "Scatter / bubble plot"},
  ...
]
```

### template-apply

Apply a template to generate a new workbook:

```bash
pytableau template-apply bar_chart \
    --output my_chart.twbx \
    --param datasource_caption="Sales Data" \
    --param dimension="Region" \
    --param measure="Revenue"
```

---

## Server commands

### server-list

List workbooks and views published to Tableau Server / Tableau Cloud:

```bash
pytableau server-list \
    --server https://tableau.corp.com \
    --site MySite \
    --token-name my_pat \
    --token-value "$PAT_VALUE"
```

### download

Download a published workbook:

```bash
pytableau download \
    --server https://tableau.corp.com \
    --site MySite \
    --token-name my_pat \
    --token-value "$PAT_VALUE" \
    --workbook "Sales Dashboard" \
    --output report.twbx
```

### publish

Publish a workbook to Tableau Server / Tableau Cloud (requires approval flag):

```bash
pytableau publish report.twbx \
    --server https://tableau.corp.com \
    --site MySite \
    --token-name my_pat \
    --token-value "$PAT_VALUE" \
    --project "Finance"
```

---

## Governance commands

### governance-lint

Lint a workbook against governance rules:

```bash
# Default rules
pytableau governance-lint report.twbx

# Custom ruleset
pytableau governance-lint report.twbx --ruleset governance.yml

# Exit with code 1 if any errors (for CI/CD)
pytableau governance-lint report.twbx --ruleset governance.yml --exit-code
```

### index-workbooks

Build a SQLite search index of workbooks:

```bash
pytableau index-workbooks ./workbooks/ --db catalog.db
pytableau index-workbooks ./workbooks/ --db catalog.db --dry-run
```

### search-index

Search the index:

```bash
# Search fields (default)
pytableau search-index revenue --db catalog.db
pytableau search-index "margin %" --db catalog.db

# Search connections
pytableau search-index prod-db.corp.com --db catalog.db --kind connection
```

---

## Fleet commands

### fleet-scan

Scan a directory and summarise fleet health:

```bash
pytableau fleet-scan ./workbooks/
pytableau fleet-scan ./workbooks/ --pattern "**/*.twbx"
```

### comply

Run a compliance ruleset against a workbook:

```bash
pytableau comply report.twbx --ruleset governance.yml
pytableau comply report.twbx --ruleset governance.yml --exit-code
```

### migrate

Bulk-migrate a fleet of workbooks:

```bash
# Dry run
pytableau migrate ./legacy/ \
    --swap old-db.corp.com=new-db.corp.com \
    --rename "Cust ID=Customer ID" \
    --output ./migrated/ \
    --dry-run

# Execute
pytableau migrate ./legacy/ \
    --swap old-db.corp.com=new-db.corp.com \
    --output ./migrated/
```

### contract-test

Verify that a workbook's extract files are consistent with its XML metadata:

```bash
pytableau contract-test report.twbx
```

---

## CI/CD integration

```yaml
# .github/workflows/tableau-qa.yml
- name: Validate workbooks
  run: |
    pip install "pytableau[cli]"
    pytableau validate ./workbooks/report.twbx
    pytableau governance-lint ./workbooks/report.twbx \
      --ruleset governance.yml \
      --exit-code
    pytableau formula-lint ./workbooks/report.twbx
```

### Pre-commit hook (git-clean)

Strip volatile XML attributes before committing `.twb` files:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: tableau-git-clean
        name: Tableau workbook git-clean
        entry: pytableau git-clean
        language: system
        files: \.twb$
```

### Dry-run in PR workflows

```yaml
- name: Preview connection swap
  run: |
    pytableau swap-connection report.twbx \
      --datasource "Sales Data" \
      --server ${{ vars.PROD_SERVER }} \
      --dry-run
```
