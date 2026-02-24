# Calculated Fields and Formulas

Tableau formula syntax, the pytableau formula parser, and calculation lint rules.

---

## Contents

1. [Tableau formula syntax](#tableau-formula-syntax)
2. [The lark-based formula parser](#the-lark-based-formula-parser)
3. [Built-in function registry](#built-in-function-registry)
4. [Calculation lint rules](#calculation-lint-rules)
5. [Linting a full workbook](#linting-a-full-workbook)
6. [CLI commands](#cli-commands)

---

## Tableau formula syntax

### Field references

Fields are always **bracketed** in Tableau formulas:

```
[Field Name]
[Order Date]
[Customer ID]
```

To reference a parameter:

```
[Parameters].[Year Filter]
```

### Aggregations

```
SUM([Revenue])
AVG([Price])
COUNT([Order ID])
COUNTD([Customer ID])    -- count distinct
MIN([Order Date])
MAX([Revenue])
MEDIAN([Price])
STDEV([Revenue])
VAR([Revenue])
ATTR([Region])           -- returns value if all rows agree, else *
```

### LOD (Level of Detail) expressions

LOD expressions compute aggregations at a specified granularity, independent of the view level of detail.

```
-- FIXED: compute at the specified dimension(s)
{FIXED [Region] : SUM([Revenue])}
{FIXED [Region], [Category] : AVG([Profit])}
{FIXED : MAX([Order Date])}    -- grand total

-- INCLUDE: add dimension(s) to the view LOD
{INCLUDE [Customer ID] : AVG([Revenue])}

-- EXCLUDE: remove dimension(s) from the view LOD
{EXCLUDE [Month] : SUM([Revenue])}
```

### Table calculations

Table calculations operate on the result set after aggregation.

```
RUNNING_SUM(SUM([Revenue]))
RUNNING_AVG(SUM([Revenue]))
WINDOW_SUM(SUM([Revenue]))
WINDOW_AVG(SUM([Revenue]), -2, 0)    -- 3-period rolling average

RANK(SUM([Revenue]))
RANK_DENSE(SUM([Revenue]))
RANK_PERCENTILE(SUM([Revenue]))

LOOKUP(SUM([Revenue]), -1)    -- previous row
LOOKUP(SUM([Revenue]), 0)     -- current row
FIRST()                       -- offset from first row
LAST()                        -- offset from last row
INDEX()                       -- 1-based row index
SIZE()                        -- number of rows in partition

TOTAL(SUM([Revenue]))         -- total for partition
PREVIOUS_VALUE(0)             -- value from previous row
```

### Date functions

```
DATEPART("year",  [Order Date])    -- 2024
DATEPART("month", [Order Date])    -- 1–12
DATEPART("day",   [Order Date])    -- 1–31
DATEPART("quarter", [Order Date])  -- 1–4
DATEPART("week",  [Order Date])    -- ISO week

DATETRUNC("month",   [Order Date]) -- first of month
DATETRUNC("quarter", [Order Date]) -- first of quarter
DATETRUNC("year",    [Order Date]) -- Jan 1

DATEDIFF("day",   [Start Date], [End Date])
DATEDIFF("month", [Start Date], [End Date])

DATEADD("day",   30, [Order Date])
DATEADD("month", -1, TODAY())

TODAY()
NOW()
YEAR([Order Date])     -- shorthand for DATEPART("year", ...)
MONTH([Order Date])
DAY([Order Date])
```

### String functions

```
CONTAINS([Name], "test")
STARTSWITH([Email], "admin")
ENDSWITH([Path], ".csv")

LEFT([Name], 3)
RIGHT([Name], 4)
MID([Name], 2, 5)
LEN([Name])

UPPER([Name])
LOWER([Name])
TRIM([Name])
LTRIM([Name])
RTRIM([Name])

REPLACE([Name], "old", "new")
SPLIT([Full Name], " ", 1)    -- first word
REGEXP_MATCH([Email], "[a-z]+@[a-z]+\.[a-z]+")
REGEXP_EXTRACT([URL], "domain=([^&]+)")
REGEXP_REPLACE([Text], "\s+", " ")

STR([Revenue])    -- convert to string
INT("42")         -- parse integer
FLOAT("3.14")     -- parse float
```

### Logical / conditional

```
IF [Revenue] > 10000 THEN "High"
ELSEIF [Revenue] > 5000 THEN "Medium"
ELSE "Low"
END

IIF([Revenue] > 0, "Positive", "Zero or Negative")

CASE [Region]
  WHEN "North" THEN "N"
  WHEN "South" THEN "S"
  ELSE "Other"
END

ISNULL([Field])           -- True if NULL
IFNULL([Field], 0)        -- replace NULL with default
ZN([Field])               -- ZN = IFNULL(x, 0)
COALESCE([A], [B], [C])   -- first non-null
```

### Type conversion

```
INT([Revenue])
FLOAT([Revenue])
STR([Revenue])
DATE([Datetime Field])
DATETIME([Date Field])
BOOL([Flag])
```

### Arithmetic

```
[Revenue] + [Cost]
[Revenue] - [Cost]
[Revenue] * 1.1
[Revenue] / [Units]
[Revenue] % 100      -- modulo
[Revenue] ^ 2        -- power
ABS([Profit])
ROUND([Revenue], 2)
CEILING([Score])
FLOOR([Score])
SQRT([Area])
EXP([Rate])
LN([Value])
LOG([Value], 10)
MIN([Revenue], [Cost])    -- scalar min (not aggregate)
MAX([Revenue], [Cost])    -- scalar max
```

---

## The lark-based formula parser

pytableau includes a full Tableau formula parser built with [lark](https://github.com/lark-parser/lark). Requires `[analysis]` extra.

```bash
pip install "pytableau[analysis]"
```

### Parsing

```python
from pytableau.calculations.parser import parse_formula, parse_safe

# Raises ParseError on invalid syntax
ast = parse_formula("SUM([Revenue]) / SUM([Cost])")

# Returns None on error instead of raising (safe for bulk processing)
ast = parse_safe("SUM([Revenue]) / SUM([Cost])")
if ast is None:
    print("Formula failed to parse")

# Parse with full AST
ast = parse_formula("""
    IF {FIXED [Region] : SUM([Revenue])} > 100000
    THEN "Top Region"
    ELSE "Standard"
    END
""")
```

### Extracting field references

```python
from pytableau.calculations.parser import extract_field_refs

refs = extract_field_refs("SUM([Revenue]) - SUM([Cost]) + [Adjustment]")
# → {"Revenue", "Cost", "Adjustment"}

# From a calculated field object
for field in ds.all_fields:
    if field.is_calculated:
        deps = extract_field_refs(field.formula)
        print(f"{field.caption} depends on: {deps}")
```

---

## Built-in function registry

Over 100 built-in Tableau functions are registered, with return types and deprecation flags.

```python
from pytableau.calculations.functions import TABLEAU_FUNCTIONS, get_function

# Look up a function
fn = TABLEAU_FUNCTIONS["DATEPART"]
print(fn.name)            # "DATEPART"
print(fn.return_type)     # "integer"
print(fn.deprecated)      # False
print(fn.description)     # docstring

# Check if a function is deprecated
fn = TABLEAU_FUNCTIONS.get("RAWSQLAGG_REAL")
if fn and fn.deprecated:
    print(f"{fn.name} is deprecated — use {fn.replacement} instead")

# List all deprecated functions
deprecated = [f for f in TABLEAU_FUNCTIONS.values() if f.deprecated]
print([f.name for f in deprecated])
```

---

## Calculation lint rules

Six built-in lint rules, each implementing `CalcLintRule`:

| Rule | What it flags | Why it matters |
|---|---|---|
| `NullComparison` | `[Field] = NULL` | Should use `ISNULL([Field])` — `= NULL` always returns False |
| `HardcodedCredential` | Passwords/tokens in formulas | Security risk — credentials in XML |
| `DivisionByZero` | Unguarded `/` without `ZN()` or `IIF` guard | Runtime errors / NULL pollution |
| `DeprecatedFunction` | Functions marked `deprecated=True` | Future compatibility |
| `EmptyFormula` | Calculated fields with blank formula | Broken field — viz will fail |
| `NestedAggregation` | `SUM(SUM([Field]))` | Tableau rejects nested aggregations |

### Using lint rules individually

```python
from pytableau.calculations.linter import NullComparison, DivisionByZero, LintIssue

rule = NullComparison()
issues: list[LintIssue] = rule.check("[Revenue] = NULL", field_name="Revenue Flag")
for issue in issues:
    print(f"[{issue.severity}] {issue.rule}: {issue.message}")

# DivisionByZero
rule = DivisionByZero()
issues = rule.check("SUM([Revenue]) / SUM([Units])", field_name="Revenue per Unit")
```

### LintIssue fields

```python
issue.rule        # "NullComparison"
issue.severity    # "error" or "warning"
issue.field       # field caption
issue.message     # human-readable description
issue.formula     # the formula that triggered the issue
```

---

## Linting a full workbook

```python
from pytableau import Workbook
from pytableau.calculations.linter import lint_workbook

wb = Workbook.open("report.twbx")
issues = lint_workbook(wb)

# Categorise
errors   = [i for i in issues if i.severity == "error"]
warnings = [i for i in issues if i.severity == "warning"]

print(f"{len(errors)} errors, {len(warnings)} warnings")
for issue in issues:
    print(f"[{issue.severity.upper():7s}] {issue.field:30s} {issue.rule}: {issue.message}")
```

### Example output

```
[ERROR  ] Revenue per Unit               DivisionByZero: Division by SUM([Units]) is not guarded against zero
[WARNING] Revenue Flag                   NullComparison: Use ISNULL() instead of = NULL
[ERROR  ] _Legacy Calc                   EmptyFormula: Calculated field has an empty formula
[WARNING] Running Revenue                DeprecatedFunction: RAWSQL_REAL is deprecated
```

---

## CLI commands

```bash
# Lint all calculated fields in a workbook
pytableau lint-calcs report.twbx

# Only show errors
pytableau lint-calcs report.twbx --severity error

# Parse a formula string and show the AST
pytableau formula-parse "SUM([Revenue]) / IIF(SUM([Units]) = 0, NULL, SUM([Units]))"

# Lint a single formula string
pytableau formula-lint "SUM([Sales]) / [Sales]"
# → [ERROR] DivisionByZero: unguarded division
```
