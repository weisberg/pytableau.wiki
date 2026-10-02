# Fleet Operations

> For the unreleased 3.0 APIs and changed transaction/compatibility contracts, see [Workbook Engineering v3](Workbook-Engineering-v3).

Scan, audit, migrate, and enforce compliance across entire directories of Tableau workbooks.

---

## Contents

1. [Overview](#overview)
2. [FleetScanner](#fleetscanner)
3. [WorkbookScan properties](#workbookscan-properties)
4. [FleetReport — HTML output](#fleetreport--html-output)
5. [MigrationPlan and MigrationEngine](#migrationplan-and-migrationengine)
6. [Compliance enforcement](#compliance-enforcement)
7. [Contract testing](#contract-testing)
8. [CLI commands](#cli-commands)

---

## Overview

The `fleet` module handles operations across hundreds of workbooks at once:

```python
from pytableau.fleet import FleetScanner, MigrationPlan, MigrationEngine
```

---

## FleetScanner

Scan a directory of workbooks and collect health metrics for every file.

```python
from pytableau.fleet import FleetScanner

scanner = FleetScanner("./workbooks/")
scanner.scan()

# Summary dict
summary = scanner.summary()
print(summary)
# {
#   "total": 47,
#   "ok": 45,
#   "errors": 2,
#   "complexity_distribution": {"A": 12, "B": 18, "C": 10, "D": 5},
#   "connection_types": {"sqlserver": 30, "hyper": 15},
#   "workbooks_with_live_connections": 30,
#   "workbooks_with_extract": 15,
#   "workbooks_with_deprecated_functions": 3,
#   "workbooks_with_custom_sql": 8,
#   "total_fields": 1240,
#   "total_calc_fields": 187,
#   "total_unused_fields": 63,
# }
```

### Glob pattern

```python
# Default: all .twb and .twbx files (recursive)
scanner = FleetScanner("./workbooks/", pattern="**/*.twb*")

# Only top-level .twbx
scanner = FleetScanner("./workbooks/", pattern="*.twbx")
```

### Accessing individual scan results

```python
scanner.scan()
for scan in scanner.scans():
    if scan.status == "error":
        print(f"ERROR: {scan.path} — {scan.error}")
    elif scan.complexity_grade in ("D", "E", "F"):
        print(f"HIGH COMPLEXITY: {scan.path} ({scan.complexity_grade})")
```

---

## WorkbookScan properties

Each `WorkbookScan` returned by `scanner.scans()` has:

| Property | Type | Description |
|---|---|---|
| `path` | `Path` | Absolute path to the workbook |
| `status` | `str` | `"ok"` or `"error"` |
| `error` | `str \| None` | Exception detail if status is `"error"` |
| `version` | `str \| None` | Tableau version string (e.g. `"2024.3.0"`) |
| `complexity_grade` | `str \| None` | Letter grade `A`–`F` |
| `complexity_score` | `int` | Raw complexity score |
| `datasource_count` | `int` | Number of non-parameter datasources |
| `worksheet_count` | `int` | Number of worksheets |
| `dashboard_count` | `int` | Number of dashboards |
| `field_count` | `int` | Total field count across all datasources |
| `calc_field_count` | `int` | Calculated field count |
| `connection_types` | `list[str]` | Distinct connection class values (e.g. `["sqlserver"]`) |
| `has_deprecated_functions` | `bool` | Any deprecated Tableau functions found |
| `has_live_connections` | `bool` | Any live (non-extract) connections |
| `has_extract` | `bool` | At least one hyper extract |
| `unused_field_count` | `int` | Fields defined but not used in any view |
| `custom_sql_count` | `int` | Number of custom SQL queries |

```python
# Serialize to dict
d = scan.to_dict()

# Filter for problem workbooks
problems = [s for s in scanner.scans()
            if s.status == "ok" and s.has_live_connections and s.has_deprecated_functions]
```

---

## FleetReport — HTML output

Generate an HTML health report from scan results:

```python
scanner = FleetScanner("./workbooks/").scan()

report = scanner.report()
report.to_html("fleet_health.html")

# Or get the raw data
data = report.to_dict()
```

The HTML report includes:
- Summary table with totals and distributions
- Per-workbook rows with grade, connection types, flags
- Error details for workbooks that failed to open

---

## MigrationPlan and MigrationEngine

Apply bulk transformations across a fleet with dry-run support.

### Building a plan

```python
from pytableau.fleet import MigrationPlan, MigrationEngine

plan = (
    MigrationPlan()
    .source_directory("./legacy/")
    .swap_connections({"old-db.corp.com": "new-db.corp.com"})
    .rename_fields({"Cust ID": "Customer ID", "Rev": "Revenue"})
    .output_directory("./migrated/")
)
```

### Fluent builder methods

```python
plan.source_directory("./legacy/")       # required — directory to scan
plan.output_directory("./migrated/")     # where to write outputs (default: same dir)
plan.pattern("**/*.twbx")               # override glob (default: **/*.twb*)
plan.target_version("2024.3")           # pin source-build version attribute
plan.swap_connections({"old": "new"})   # map old server → new server
plan.rename_fields({"Old Name": "New"}) # map old caption → new caption
plan.validate_all()                      # validate each workbook after migration
```

### Dry run (preview changes without writing)

```python
report = MigrationEngine(plan).execute(dry_run=True)
print(report)
# [DRY RUN] 47 scanned, 32 migrated, 15 skipped, 0 errors

for result in report.results:
    if result.status == "migrated":
        print(f"{result.path.name}:")
        for change in result.changes:
            print(f"  • {change}")
```

### Execute migration

```python
report = MigrationEngine(plan).execute()
print(report)
# 47 scanned, 32 migrated, 15 skipped, 0 errors

# Per-workbook results
for result in report.results:
    print(f"{result.path.name}: {result.status}")
    if result.output_path:
        print(f"  → {result.output_path}")
```

### MigrationResult properties

| Property | Description |
|---|---|
| `path` | Source workbook path |
| `output_path` | Where the file was saved (None on dry run or skip) |
| `status` | `"migrated"`, `"skipped"`, or `"error"` |
| `changes` | List of human-readable change descriptions |
| `error` | Exception detail if status is `"error"` |

### MigrationReport properties

```python
report.total      # total workbooks scanned
report.migrated   # count with at least one change applied
report.skipped    # count with no applicable changes
report.errors     # count that failed to open
report.dry_run    # True if this was a dry run
report.to_dict()  # serializable dict with full per-workbook details
```

---

## Compliance enforcement

Load a compliance YAML file (same format as governance rulesets) and run it against a workbook:

```python
from pytableau.fleet.compliance import load_compliance_config
from pytableau import Workbook

ruleset = load_compliance_config("governance.yml")
wb = Workbook.open("report.twbx")
issues = ruleset.check(wb)

errors = [i for i in issues if i.severity == "error"]
if errors:
    print(f"FAILED: {len(errors)} compliance errors")
    for issue in errors:
        print(f"  [{issue.rule}] {issue.message}")
```

Via CLI:

```bash
# Check a workbook against a compliance policy
pytableau comply report.twbx --ruleset governance.yml

# Exit with code 1 on any error (for CI/CD pipelines)
pytableau comply report.twbx --ruleset governance.yml --exit-code
```

---

## Contract testing

Verify that a datasource's `.hyper` file is consistent with its XML metadata:

```python
from pytableau import Workbook

wb = Workbook.open("report.twbx")
ds = wb.datasources["Sales Data"]
issues = ds.hyper.contract_test(ds)

if issues:
    for issue in issues:
        print(f"Contract violation: {issue}")
else:
    print("Extract is consistent with datasource metadata")
```

Via CLI:

```bash
pytableau contract-test report.twbx
```

Checks performed:
1. Connection `class_` is `"hyper"`
2. `.hyper` file exists on disk
3. Schema column names match `metadata-records` local names

---

## CLI commands

### fleet-scan

Scan a directory and print a summary table:

```bash
pytableau fleet-scan ./workbooks/
pytableau fleet-scan ./workbooks/ --pattern "**/*.twbx"
```

### comply

Run a governance ruleset against a workbook:

```bash
pytableau comply report.twbx --ruleset governance.yml
pytableau comply report.twbx --ruleset governance.yml --exit-code
```

### migrate

Bulk-migrate a directory:

```bash
# Dry run first (shows changes without writing)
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

Verify extract consistency:

```bash
pytableau contract-test report.twbx
```

### governance-lint / index-workbooks / search-index

See [Governance and Linting](Governance-and-Linting) for the full governance CLI reference.
