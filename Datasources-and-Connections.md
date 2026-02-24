# Datasources and Connections

How to access and mutate datasources, connections, fields, and parameters.

---

## Contents

1. [Accessing datasources](#accessing-datasources)
2. [Datasource properties](#datasource-properties)
3. [Connections](#connections)
4. [Swapping connections (CI/CD promotion)](#swapping-connections-cicd-promotion)
5. [Auditing connections](#auditing-connections)
6. [Fields](#fields)
7. [Field mutations](#field-mutations)
8. [Parameters](#parameters)

---

## Accessing datasources

```python
from pytableau import Workbook

wb = Workbook.open("report.twbx")

# All datasources (including the special Parameters datasource)
print(wb.datasources.names)        # ["Sales Data", "Parameters"]

# By index
ds = wb.datasources[0]

# By display caption
ds = wb.datasources["Sales Data"]

# Iterate
for ds in wb.datasources:
    if ds.name != "Parameters":
        print(ds.caption, len(ds.connections))
```

---

## Datasource properties

```python
ds = wb.datasources["Sales Data"]

ds.name         # internal XML name, e.g. "federated.1a2b3c4d"
ds.caption      # display name shown in the UI: "Sales Data"

ds.connections  # list of Connection objects (usually one)
ds.fields       # raw column fields only (no calculated fields)
ds.all_fields   # columns + calculated fields — always prefer this
```

> **Note:** Always use `ds.all_fields`, not `ds.fields`, when you need all fields including calculated ones. `ds.fields` returns only raw datasource columns.

---

## Connections

```python
conn = ds.connections[0]

conn.class_     # "hyper", "sqlserver", "postgres", "snowflake", etc.
conn.server     # hostname or IP
conn.dbname     # database / schema name
conn.username   # username (if set; no password is stored here)
conn.port       # port number as string (or None)

# Mutate directly
conn.server = "prod-db.corp.com"
conn.dbname = "analytics_prod"
conn.username = "svc_tableau_prod"
```

### Common `class_` values

| `class_` | Database |
|---|---|
| `hyper` | Tableau Hyper extract (local file) |
| `sqlserver` | Microsoft SQL Server |
| `postgres` | PostgreSQL |
| `mysql` | MySQL / MariaDB |
| `snowflake` | Snowflake |
| `bigquery` | Google BigQuery |
| `redshift` | Amazon Redshift |
| `oracle` | Oracle Database |
| `athena` | Amazon Athena |
| `databricks` | Databricks |
| `excel-direct` | Excel file |
| `textscan` | CSV / text file |

---

## Swapping connections (CI/CD promotion)

`swap_connection()` updates only the attributes you provide, leaving others unchanged.

```python
# Swap server and dbname for all datasources
wb = Workbook.open("report.twbx")

for ds in wb.datasources:
    ds.swap_connection(
        server="prod-db.corp.com",
        dbname="analytics_prod",
    )

wb.save_as("report_prod.twbx")
```

```python
# Swap only the server
ds.swap_connection(server="new-server.corp.com")

# Swap username too
ds.swap_connection(server="prod-db.corp.com", username="svc_prod")
```

### Using WorkbookTransaction for atomic swaps

```python
with wb.transaction() as txn:
    txn.swap_connection("Sales Data",  server="prod-db.corp.com", dbname="analytics_prod")
    txn.swap_connection("HR Data",     server="prod-db.corp.com", dbname="hr_prod")
    # If either fails, both are rolled back
```

### Full promotion pattern with environment config

```python
import json
from pytableau import Workbook

config = json.loads(Path("environments.json").read_text())
env = config["production"]

wb = Workbook.open("report_dev.twbx")
for ds in wb.datasources:
    ds.swap_connection(**env["connection"])
wb.save_as("report_prod.twbx")
```

---

## Auditing connections

`audit_connections()` returns all connection strings without exposing passwords — useful for security reviews and documentation.

```python
conns = wb.audit_connections()

# Returns list of dicts:
# [
#   {
#     "datasource": "Sales Data",
#     "class_": "sqlserver",
#     "server": "dev-db.corp.com",
#     "dbname": "analytics_dev",
#     "username": "svc_tableau",
#     "port": "1433"
#   },
#   {
#     "datasource": "HR Data",
#     "class_": "postgres",
#     "server": "pg-dev.corp.com",
#     "dbname": "hr",
#     "username": "readonly",
#     "port": "5432"
#   }
# ]

for conn in conns:
    print(f"{conn['datasource']}: {conn['class_']} @ {conn['server']}/{conn['dbname']}")
```

From the CLI:

```bash
pytableau audit-connections report.twbx
```

---

## Fields

```python
ds = wb.datasources["Sales Data"]

# Access by caption
field = ds.all_fields["Revenue"]
field = ds.all_fields["Margin %"]

# Iterate all fields
for field in ds.all_fields:
    print(f"{field.caption:30s} {field.datatype:10s} {field.role}")

# Filter to calculated fields only
calcs = [f for f in ds.all_fields if f.is_calculated]
for f in calcs:
    print(f"{f.caption}: {f.formula}")
```

### Field properties

```python
field.caption         # "Revenue" — display name
field.name            # "[Revenue]" — bracketed internal XML name
field.datatype        # "real", "string", "integer", "boolean", "date", "datetime"
field.role            # "measure" or "dimension"
field.type            # "quantitative", "nominal", "ordinal"
field.is_calculated   # True if this field has a formula
field.formula         # "SUM([Sales]) - SUM([Cost])"  (None for non-calculated)
field.hidden          # True if hidden from the UI
field.xml_node        # raw lxml _Element for escape-hatch access
```

### available_fields() for automation

Returns a flat list of dicts — useful for agents and automation pipelines that can't use Python objects directly:

```python
fields = ds.available_fields()
# [
#   {"caption": "Region",   "datatype": "string", "role": "dimension",
#    "is_calculated": False, "formula": None, "hidden": False},
#   {"caption": "Revenue",  "datatype": "real",   "role": "measure",
#    "is_calculated": False, "formula": None, "hidden": False},
#   {"caption": "Margin %", "datatype": "real",   "role": "measure",
#    "is_calculated": True,
#    "formula": "(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])",
#    "hidden": False},
# ]
```

---

## Field mutations

### Rename a field

```python
ds.rename_field("Old Name", "New Name")

# If the field is not found, FieldNotFoundError is raised with a suggestion:
# FieldNotFoundError: Field 'Revnue' not found.
# suggestion: "Did you mean: 'Revenue'?"
```

From the CLI:

```bash
pytableau rename-field report.twb \
    --datasource "Sales Data" \
    --from "Old Revenue" \
    --to "Revenue"
```

### Add a calculated field

```python
ds.add_calculated_field(
    caption="Margin %",
    formula="(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])",
    datatype="real",
    role="measure",
)

# Simpler fields
ds.add_calculated_field(
    caption="Is High Value",
    formula="IF [Revenue] > 10000 THEN TRUE ELSE FALSE END",
    datatype="boolean",
    role="dimension",
)
```

### Remove a field

```python
ds.remove_field("Deprecated KPI")

# Raises FieldNotFoundError if not found (with suggestion)
```

### Hide / unhide a field

```python
field = ds.all_fields["Internal ID"]
field.xml_node.attrib["hidden"] = "true"   # escape hatch
```

### Change datatype or role (escape hatch)

```python
field = ds.all_fields["Revenue"]
field.xml_node.attrib["datatype"] = "integer"
field.xml_node.attrib["role"] = "dimension"
field.xml_node.attrib["type"] = "nominal"
```

---

## Parameters

Parameters are stored as a special `"Parameters"` datasource. pytableau surfaces them via `wb.parameters`.

```python
# Access parameters
param = wb.parameters["Year Filter"]
param = wb.parameters[0]

# Properties
param.name              # "[Year Filter]" — bracketed internal name
param.caption           # "Year Filter" — display name
param.datatype          # "integer", "string", "real", "boolean", "date", "datetime"
param.value             # current value (Python-typed)
param.domain_type       # ParameterDomainType.LIST | .RANGE | .ANY

# For LIST domain
param.allowable_values  # ["Q1 2024", "Q2 2024", "Q3 2024", "Q4 2024"]

# For RANGE domain
param.min_value         # 2020
param.max_value         # 2025

# Mutate current value
param.value = 2025
```

### ParameterDomainType

```python
from pytableau.constants import ParameterDomainType

ParameterDomainType.LIST    # value must be from allowable_values
ParameterDomainType.RANGE   # value must be within [min_value, max_value]
ParameterDomainType.ANY     # any value accepted
```

### Example: dynamic date filter

```python
from datetime import date

wb = Workbook.open("report.twbx")

# Set the "As of Date" parameter to today
param = wb.parameters["As of Date"]
param.value = date.today().isoformat()   # "2025-03-15"

wb.save_as("report_today.twbx")
```
