# Governance and Linting

Enforce naming conventions, data quality policies, and security standards across Tableau workbooks.

---

## Contents

1. [Overview](#overview)
2. [Built-in governance rules](#built-in-governance-rules)
3. [GovernanceLintIssue](#governancelintissue)
4. [GovernanceRuleset — programmatic](#governanceruleset--programmatic)
5. [GovernanceRuleset — from YAML](#governanceruleset--from-yaml)
6. [YAML ruleset format](#yaml-ruleset-format)
7. [lint_with_ruleset()](#lint_with_ruleset)
8. [WorkbookIndex — cross-workbook search](#workbookindex--cross-workbook-search)
9. [CLI commands](#cli-commands)

---

## Overview

The `governance` module provides two independent capabilities:

1. **Workbook-level lint rules** — check naming conventions, live connections, PII exposure, complexity, deprecated functions, and custom SQL across a single workbook
2. **WorkbookIndex** — SQLite-backed index for searching fields and connections across hundreds of workbooks

```bash
pip install "pytableau[governance]"   # adds PyYAML for YAML ruleset loading
```

---

## Built-in governance rules

| Rule class | Key config | What it flags |
|---|---|---|
| `NamingConventionRule` | `field_pattern: str` | Fields whose caption doesn't match the regex pattern |
| `NoLiveConnectionsRule` | — | Datasources without an extract (live connections) |
| `NoPIIFieldsRule` | `patterns: list[str]` | Fields matching PII keyword patterns (case-insensitive) |
| `MaxComplexityRule` | `max_score: int` | Workbooks exceeding a complexity score threshold |
| `NoDeprecatedFunctionsRule` | — | Calculated fields using deprecated Tableau functions |
| `CustomSQLAuditRule` | — | Workbooks containing any custom SQL |

All rule classes accept `severity: str = "warning"` as a keyword argument (`"warning"` or `"error"`).

---

## GovernanceLintIssue

```python
from pytableau.governance import GovernanceLintIssue

# A frozen dataclass — immutable after creation
issue = GovernanceLintIssue(
    rule="NamingConventionRule",
    severity="warning",
    message="Field 'revenue' does not match pattern '^[A-Z]'",
    workbook="report.twb",   # optional; populated by fleet tools
)

print(issue.rule)       # "NamingConventionRule"
print(issue.severity)   # "warning"
print(issue.message)    # "Field 'revenue' does not match..."
print(issue.workbook)   # "report.twb"
```

---

## GovernanceRuleset — programmatic

```python
from pytableau.governance import GovernanceRuleset
from pytableau.governance.rules import (
    NamingConventionRule,
    NoLiveConnectionsRule,
    NoPIIFieldsRule,
    MaxComplexityRule,
    NoDeprecatedFunctionsRule,
    CustomSQLAuditRule,
)

ruleset = GovernanceRuleset(rules=[
    NamingConventionRule(
        field_pattern=r"^[A-Z][a-zA-Z0-9 ]+$",
        severity="warning",
    ),
    NoLiveConnectionsRule(severity="error"),
    NoPIIFieldsRule(
        patterns=["email", "ssn", r"credit.?card", "phone", "dob", "date.of.birth"],
        severity="error",
    ),
    MaxComplexityRule(max_score=150, severity="warning"),
    NoDeprecatedFunctionsRule(severity="error"),
    CustomSQLAuditRule(severity="warning"),
])

issues = ruleset.check(wb)
errors   = [i for i in issues if i.severity == "error"]
warnings = [i for i in issues if i.severity == "warning"]

print(f"{len(errors)} errors, {len(warnings)} warnings")
for issue in issues:
    print(f"[{issue.severity.upper():7s}] {issue.rule}: {issue.message}")
```

### GovernanceRuleset.default()

```python
# All 6 rules with default configuration
ruleset = GovernanceRuleset.default()
issues = ruleset.check(wb)
```

---

## GovernanceRuleset — from YAML

```python
ruleset = GovernanceRuleset.from_yaml("governance.yml")
issues = ruleset.check(wb)
```

```python
# From a dict (e.g. loaded from another source)
ruleset = GovernanceRuleset.from_dict({
    "rules": {
        "no_live_connections": {"enabled": True, "severity": "error"},
        "naming_conventions":  {"enabled": True, "field_pattern": "^[A-Z]"},
    }
})
```

---

## YAML ruleset format

```yaml
# governance.yml
rules:
  naming_conventions:
    enabled: true
    field_pattern: "^[A-Z][a-zA-Z0-9 ]+$"   # regex pattern for field captions
    severity: warning

  no_live_connections:
    enabled: true
    severity: error             # flag live connections as errors (fail CI/CD)

  no_pii_fields:
    enabled: true
    patterns:                   # case-insensitive substring / regex matches
      - email
      - ssn
      - social.security
      - credit.?card
      - phone
      - mobile
      - dob
      - date.of.birth
      - passport
    severity: error

  max_complexity:
    enabled: true
    max_score: 150              # workbooks with score > 150 are flagged
    severity: warning

  no_deprecated_functions:
    enabled: true
    severity: error             # RAWSQL, old RAWSQLAGG, etc.

  custom_sql_audit:
    enabled: true
    severity: warning           # flag but don't fail
```

Rule names map to classes:

| YAML key | Rule class |
|---|---|
| `naming_conventions` | `NamingConventionRule` |
| `no_live_connections` | `NoLiveConnectionsRule` |
| `no_pii_fields` | `NoPIIFieldsRule` |
| `max_complexity` | `MaxComplexityRule` |
| `no_deprecated_functions` | `NoDeprecatedFunctionsRule` |
| `custom_sql_audit` | `CustomSQLAuditRule` |

Rules with `enabled: false` are skipped.

---

## lint_with_ruleset()

Shorthand that calls `ruleset.check(wb)`:

```python
from pytableau.governance import lint_with_ruleset

issues = lint_with_ruleset(wb, ruleset)
```

---

## WorkbookIndex — cross-workbook search

`WorkbookIndex` builds a SQLite database of all fields and connections across a directory of workbooks, enabling fast cross-workbook search.

### Schema

Three tables:
- `workbooks (id, path, version, indexed_at)`
- `fields (id, workbook_id, datasource, caption, formula, is_calculated)`
- `connections (id, workbook_id, datasource, class_, server, dbname)`

### Basic usage

```python
from pytableau.governance import WorkbookIndex

# In-memory (not persisted)
with WorkbookIndex() as idx:
    idx.add("report.twb")
    results = idx.search_field("revenue")
    print(results)

# Persistent SQLite database
with WorkbookIndex("catalog.db") as idx:
    # Index a directory
    count = idx.add_directory("/workbooks/", pattern="**/*.twb")
    print(f"Indexed {count} workbooks")

    # Re-add an existing workbook (upserts — delete old, insert new)
    idx.add("/workbooks/report.twb")

    # Remove a workbook from the index
    idx.remove("/workbooks/old_report.twb")
```

### Field search

```python
with WorkbookIndex("catalog.db") as idx:
    # Partial match (default)
    results = idx.search_field("revenue")
    # → [{"workbook": "/workbooks/sales.twb", "datasource": "Sales Data",
    #     "caption": "Revenue", "formula": None, "is_calculated": False}, ...]

    # Exact match
    results = idx.search_field("Revenue", exact=True)

    # Only calculated fields
    calcs = [r for r in idx.search_field("margin") if r["is_calculated"]]
    for r in calcs:
        print(f"{r['workbook']} / {r['datasource']}: {r['caption']}")
        print(f"  formula: {r['formula']}")
```

### Connection search

```python
with WorkbookIndex("catalog.db") as idx:
    # Find all workbooks connecting to a server
    results = idx.search_connection("prod-db.corp.com")
    # → [{"workbook": "...", "datasource": "...", "class_": "sqlserver",
    #     "server": "prod-db.corp.com", "dbname": "analytics"}, ...]

    # Find all Snowflake connections
    results = idx.search_connection("snowflake")
```

### Inventory

```python
with WorkbookIndex("catalog.db") as idx:
    # All indexed workbooks
    workbooks = idx.all_workbooks()
    # → [{"path": "/workbooks/sales.twb", "version": "2024.3.0", "indexed_at": "..."}, ...]

    # Summary statistics
    summary = idx.summary()
    # {
    #   "workbooks": 42,
    #   "fields": 1837,
    #   "calculated_fields": 203,
    #   "connections": 89
    # }
```

### Without context manager

```python
idx = WorkbookIndex("catalog.db")
try:
    idx.add_directory("/workbooks/")
    results = idx.search_field("revenue")
finally:
    idx.close()
```

---

## CLI commands

```bash
# Lint a single workbook with default rules
pytableau governance-lint report.twbx

# Lint with a custom ruleset
pytableau governance-lint report.twbx --ruleset governance.yml

# Exit with code 1 if any error-severity issues found (for CI/CD)
pytableau governance-lint report.twbx --ruleset governance.yml --exit-code

# Index a directory of workbooks
pytableau index-workbooks ./workbooks/ --db catalog.db

# Search indexed fields
pytableau search-index revenue --db catalog.db
pytableau search-index "margin %" --db catalog.db

# Search indexed connections
pytableau search-index prod-db.corp.com --db catalog.db --kind connection
```

### CI/CD integration

```yaml
# .github/workflows/governance.yml
- name: Governance lint
  run: |
    pip install "pytableau[governance]"
    pytableau governance-lint ./workbooks/report.twbx \
      --ruleset governance.yml \
      --exit-code
```
