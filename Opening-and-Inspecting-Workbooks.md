# Opening and Inspecting Workbooks

How to open, read, inspect, diff, and save Tableau workbooks with pytableau.

---

## Contents

1. [Opening workbooks](#opening-workbooks)
2. [Basic inspection](#basic-inspection)
3. [The catalog](#the-catalog)
4. [Complexity analysis](#complexity-analysis)
5. [Field lineage](#field-lineage)
6. [WorkbookDiff and WorkbookPatch](#workbookdiff-and-workbookpatch)
7. [Describe for agents / LLMs](#describe-for-agents--llms)
8. [Saving](#saving)

---

## Opening workbooks

```python
from pytableau import Workbook

# Open a .twb or .twbx — format auto-detected from extension
wb = Workbook.open("report.twb")
wb = Workbook.open("report.twbx")
wb = Workbook.open("/absolute/path/to/report.twbx")

# Create an empty workbook
wb = Workbook.new()
wb = Workbook.new(version="2024.3")    # set Tableau Desktop version string

# Build from a YAML / JSON / dict spec
from pytableau.build import from_spec
wb = from_spec("spec.yml")
wb = Workbook.from_spec("spec.yml")    # classmethod alias
```

`Workbook.open()` raises `FileNotFoundError` if the path doesn't exist and `InvalidWorkbookError` if the XML cannot be parsed.

---

## Basic inspection

```python
wb.version                  # "2024.3.0" — Tableau Desktop version that last saved it
wb.source_platform          # "mac" or "win"

# Collections — all support indexing by name or integer
wb.datasources              # all datasources (including Parameters)
wb.datasources.names        # ["Sales Data", "Parameters"]
wb.datasources[0]           # first datasource
wb.datasources["Sales Data"] # by display name

wb.worksheets               # all worksheet tabs
wb.worksheets.names         # ["Revenue by Region", "Trend Over Time"]
wb.worksheets["Revenue by Region"]

wb.dashboards               # all dashboard tabs
wb.dashboards.names         # ["Executive Summary"]

wb.parameters               # parameter objects (from the Parameters datasource)
wb.parameters.names         # ["Year Filter", "Region Filter"]
wb.parameters["Year Filter"]
```

### Quick one-liner summary

```python
print(wb)
# Workbook(version=2024.3.0, datasources=2, worksheets=5, dashboards=2)
```

---

## The catalog

`wb.catalog()` returns a `WorkbookCatalog` with cross-datasource views of fields, connections, and more.

```python
catalog = wb.catalog()

# All fields across all datasources
for field in catalog.all_fields:
    print(f"[{field.datasource}] {field.caption} ({field.datatype}, {field.role})")

# Only calculated fields
for field in catalog.calculated_fields:
    print(f"{field.caption}: {field.formula}")

# All connections
for conn in catalog.connections:
    print(f"{conn.datasource}: {conn.class_} @ {conn.server}/{conn.dbname}")

# Custom SQL — returns list of strings
custom_sql = catalog.custom_sql_audit()
if custom_sql:
    print("WARNING: workbook contains custom SQL")
    for sql in custom_sql:
        print(sql[:200])

# Field by name (cross-datasource search)
field = catalog.find_field("Revenue")
print(field.formula if field.is_calculated else "(not calculated)")
```

---

## Complexity analysis

Complexity analysis scores a workbook across multiple dimensions and assigns a letter grade.

```python
from pytableau.inspect.complexity import analyze_complexity

report = analyze_complexity(wb)

print(report.grade)        # "A", "B", "C", "D", or "F"
print(report.score)        # numeric score (higher = more complex)
print(report.breakdown)    # dict of contributing factors and their scores
# {
#   "calculated_field_count": 12,
#   "nested_calc_depth": 3,
#   "filter_count": 8,
#   "lod_count": 2,
#   "table_calc_count": 1,
#   "datasource_count": 2,
#   ...
# }

# Grade thresholds (approximate)
# A: score ≤ 50
# B: score ≤ 100
# C: score ≤ 150
# D: score ≤ 200
# F: score > 200
```

From the CLI:

```bash
pytableau complexity report.twbx
pytableau complexity report.twbx --threshold B   # exit 1 if grade worse than B
```

---

## Field lineage

Field lineage builds a directed graph of field dependencies using networkx.

```python
lineage = wb.lineage()                           # returns FieldLineage (wraps a DiGraph)

# What does [Margin %] depend on?
deps = lineage.dependencies("Margin %")
# → {"Revenue", "Cost"}

# What directly uses [Region]?
used_by = lineage.used_by("Region")
# → {"Revenue by Region (worksheet)", "Color encoding"}

# Full upstream tree (recursive)
upstream = lineage.upstream("Margin %")

# Full downstream tree
downstream = lineage.downstream("Revenue")

# Which calculated fields have no downstream usage? (dead fields)
dead = lineage.orphaned_fields()

# Render as Mermaid diagram
print(lineage.to_mermaid())
```

Requires the `[analysis]` extra:

```bash
pip install "pytableau[analysis]"
```

---

## WorkbookDiff and WorkbookPatch

Semantic diff between two workbooks — tracks added/changed/removed datasources, fields, worksheets, and dashboards.

```python
from pytableau.inspect.diff import diff_workbooks, WorkbookDiff

# Compare two files directly
diff = diff_workbooks("before.twb", "after.twb")

# Or from Workbook objects
diff = WorkbookDiff.from_workbooks(wb_before, wb_after)

# Human-readable summary
print(diff.summary())
# "+ field 'Margin %' added to Sales Data"
# "~ field 'Revenue' formula changed in Sales Data"
# "- worksheet 'Old Report' removed"

# Keep-a-Changelog Markdown
print(diff.to_changelog())
# ## [Unreleased]
# ### Added
# - Field `Margin %` in datasource `Sales Data`
# ### Changed
# - Field `Revenue` formula updated in `Sales Data`
# ### Removed
# - Worksheet `Old Report`

# JSON patch for programmatic application
patch = diff.to_patch()
patch.apply("before.twb", "patched.twb")

# Check if there are any differences
if not diff.has_changes():
    print("No differences")
```

From the CLI:

```bash
pytableau diff before.twb after.twb
pytableau diff before.twb after.twb --changelog
pytableau patch before.twb patch.json --output patched.twb
```

---

## Describe for agents / LLMs

`wb.describe()` returns a JSON-safe dict summarising the workbook structure — suitable for passing to an LLM or automation pipeline.

```python
import json

info = wb.describe()

# Structure:
# {
#   "version": "2024.3.0",
#   "datasources": [
#     {
#       "name": "federated.1a2b3c",
#       "caption": "Sales Data",
#       "fields": [
#         {"caption": "Region", "datatype": "string", "role": "dimension",
#          "is_calculated": False, "formula": None, "hidden": False},
#         {"caption": "Margin %", "datatype": "real", "role": "measure",
#          "is_calculated": True,
#          "formula": "(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])",
#          "hidden": False},
#       ],
#       "connections": [
#         {"class_": "hyper", "server": None, "dbname": "sales_data.hyper"}
#       ]
#     }
#   ],
#   "worksheets": [{"name": "Revenue by Region", "datasource": "..."}],
#   "dashboards": [{"name": "Executive Summary", "sheets": ["Revenue by Region"]}],
#   "parameters": [{"name": "Year Filter", "datatype": "integer", "value": 2024}]
# }

# Pass to an LLM
prompt = f"""
Here is a Tableau workbook structure. Help me understand what it does.

{json.dumps(info, indent=2)}
"""
```

`wb.capabilities()` summarises what optional extras are in use:

```python
caps = wb.capabilities()
# {
#   "has_hyper": True,
#   "has_server": False,
#   "has_calculations": True,
#   "has_parameters": True,
#   "extras": ["hyper"],
#   "counts": {
#     "datasources": 2, "worksheets": 5, "dashboards": 2,
#     "calculated_fields": 12, "parameters": 3
#   }
# }
```

---

## Saving

```python
# Overwrite in place (same format as opened)
wb.save()

# Save to a new path
wb.save_as("output.twb")         # plain XML (no extract data bundled)
wb.save_as("output.twbx")        # ZIP package (bundles any attached .hyper files)
wb.save_as("/abs/path/out.twbx")

# Save as canonical XML (VCS-friendly — sorted attributes, no volatile IDs)
from pytableau.xml.canonical import git_clean
clean_xml = git_clean(wb)
Path("report.clean.twb").write_text(clean_xml, encoding="utf-8")
```

From the CLI:

```bash
pytableau inspect report.twbx
pytableau catalog report.twbx --format json
pytableau to-json report.twbx > report.json
pytableau git-clean report.twb > report.clean.twb
```
