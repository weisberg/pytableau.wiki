# Transactions and Agent Ergonomics

> For the unreleased 3.0 APIs and changed transaction/compatibility contracts, see [Workbook Engineering v3](Workbook-Engineering-v3).

Atomic multi-step mutations, discovery helpers, and structured receipts for AI agent integrations.

---

## Contents

1. [WorkbookTransaction](#workbooktransaction)
2. [Rollback semantics](#rollback-semantics)
3. [Transaction methods](#transaction-methods)
4. [WorkbookDiscovery](#workbookdiscovery)
5. [MutationReceipt](#mutationreceipt)
6. [Exception hierarchy](#exception-hierarchy)

---

## WorkbookTransaction

`WorkbookTransaction` is a context manager that captures a **deep copy of the workbook XML on entry** and restores it automatically if any exception propagates through the `with` block. All mutations inside the block either all succeed or none of them take effect.

```python
from pytableau import Workbook

wb = Workbook.open("report.twbx")

with wb.transaction() as tx:
    tx.swap_connection("Sales Data", server="prod-db.corp.com", dbname="analytics_prod")
    tx.rename_field("Sales Data", "Rev", "Revenue")
    tx.add_calculated_field("Sales Data", "Margin", "[Revenue] - [Cost]")
    # If any step raises an exception, the workbook is fully rolled back

wb.save_as("report_prod.twbx")
```

Obtain the transaction via `wb.transaction()` — do not instantiate `WorkbookTransaction` directly.

---

## Rollback semantics

- **On success** (no exception): all mutations are committed in-memory. The workbook is **not** saved to disk automatically — call `wb.save()` or `wb.save_as()` afterwards.
- **On exception**: the XML tree is restored to its exact state before `__enter__`, leaving the in-memory workbook completely unchanged. The exception propagates normally.

```python
try:
    with wb.transaction() as tx:
        tx.rename_field("Sales Data", "Old Name", "New Name")
        tx.rename_field("Sales Data", "Nonexistent Field", "Oops")  # raises FieldNotFoundError
except Exception as e:
    print(f"Transaction rolled back: {e}")
    # workbook is unchanged — "Old Name" was NOT renamed
```

---

## Transaction methods

All methods delegate to the underlying datasource. `datasource_name` is matched by caption.

### swap_connection()

```python
tx.swap_connection(
    "Sales Data",
    server="prod-db.corp.com",
    dbname="analytics_prod",
    username="svc_tableau_prod",
)
```

### rename_field()

```python
tx.rename_field("Sales Data", "Old Caption", "New Caption")
```

### add_calculated_field()

```python
tx.add_calculated_field(
    "Sales Data",
    caption="Margin %",
    formula="(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])",
    datatype="real",
    role="measure",
)
```

### remove_field()

```python
tx.remove_field("Sales Data", "Deprecated KPI")
```

### Multi-datasource pattern

```python
with wb.transaction() as tx:
    for ds_name in ["Sales Data", "HR Data", "Finance Data"]:
        tx.swap_connection(ds_name, server="prod-db.corp.com")
```

---

## WorkbookDiscovery

`WorkbookDiscovery` provides structured read-only introspection methods designed for AI agents and automation pipelines that consume JSON-serializable output.

```python
from pytableau.agents.discovery import WorkbookDiscovery
from pytableau import Workbook

wb = Workbook.open("report.twbx")
disc = WorkbookDiscovery(wb)
```

### describe()

High-level overview of the workbook:

```python
info = disc.describe()
# {
#   "version": "2024.3.0",
#   "datasources": ["Sales Data", "HR Data"],
#   "worksheets": ["Revenue by Region", "Trend", "Top 10"],
#   "dashboards": ["Executive Summary"],
#   "parameter_count": 2,
# }
```

### list_fields()

```python
fields = disc.list_fields()
# [
#   {"datasource": "Sales Data", "caption": "Region",
#    "datatype": "string", "role": "dimension",
#    "is_calculated": False, "formula": None},
#   {"datasource": "Sales Data", "caption": "Margin %",
#    "datatype": "real", "role": "measure",
#    "is_calculated": True,
#    "formula": "(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])"},
#   ...
# ]

# Filter to one datasource
fields = disc.list_fields(datasource="Sales Data")

# Only calculated fields
calcs = [f for f in disc.list_fields() if f["is_calculated"]]
```

### list_connections()

```python
conns = disc.list_connections()
# [
#   {"datasource": "Sales Data", "class_": "sqlserver",
#    "server": "dev-db.corp.com", "dbname": "analytics"},
#   ...
# ]
```

### search_fields()

Fuzzy substring search across all field captions:

```python
results = disc.search_fields("revenue")
# Returns all fields whose caption contains "revenue" (case-insensitive)
```

---

## MutationReceipt

Every mutation method in `WorkbookDiscovery` returns a `MutationReceipt` — a structured record suitable for AI agents to report back to orchestrators.

```python
from pytableau.agents.receipts import MutationReceipt

receipt = MutationReceipt(
    action="rename_field",
    datasource="Sales Data",
    before="Rev",
    after="Revenue",
    success=True,
)

print(receipt.to_dict())
# {
#   "action": "rename_field",
#   "datasource": "Sales Data",
#   "before": "Rev",
#   "after": "Revenue",
#   "success": True,
#   "error": None,
# }
```

Receipts are returned directly from agent-facing mutation wrappers:

```python
from pytableau.agents.discovery import WorkbookDiscovery

disc = WorkbookDiscovery(wb)
receipt = disc.rename_field("Sales Data", "Rev", "Revenue")
print(receipt.success)   # True
print(receipt.to_dict()) # serializable for agent response payload
```

---

## Exception hierarchy

All pytableau exceptions inherit from `PyTableauError`. The full hierarchy:

```
PyTableauError
├── WorkbookError
│   ├── WorkbookNotFoundError
│   └── WorkbookParseError
├── DatasourceError
│   └── DatasourceNotFoundError
├── FieldError
│   ├── FieldNotFoundError      # has .suggestion attribute
│   └── DuplicateFieldError
├── ConnectionError → TableauConnectionError (alias)
├── TemplateError
├── BuildError
├── ExtractError
└── ServerError
    ├── AuthenticationError
    └── PublishError
```

### FieldNotFoundError suggestion

When a field is not found, pytableau includes a fuzzy suggestion:

```python
from pytableau.exceptions import FieldNotFoundError

try:
    ds.rename_field("Revnue", "Revenue")
except FieldNotFoundError as e:
    print(e)            # Field 'Revnue' not found.
    print(e.suggestion) # Did you mean: 'Revenue'?
```

### Catching specific errors

```python
from pytableau.exceptions import (
    PyTableauError,
    FieldNotFoundError,
    DatasourceNotFoundError,
    TableauConnectionError,
)

try:
    with wb.transaction() as tx:
        tx.rename_field("Sales Data", "Old", "New")
except FieldNotFoundError as e:
    print(f"Field not found: {e.suggestion}")
except DatasourceNotFoundError as e:
    print(f"Datasource not found: {e}")
except PyTableauError as e:
    print(f"pytableau error: {e}")
```
