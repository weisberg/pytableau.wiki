# Extract Management

> For the unreleased 3.0 APIs and changed transaction/compatibility contracts, see [Workbook Engineering v3](Workbook-Engineering-v3).

Creating, refreshing, and managing Tableau `.hyper` extract files with pytableau.

---

## Contents

1. [What is a Hyper extract?](#what-is-a-hyper-extract)
2. [Required dependencies](#required-dependencies)
3. [Creating an extract from a DataFrame](#creating-an-extract-from-a-dataframe)
4. [Full refresh](#full-refresh)
5. [Attaching an existing .hyper file](#attaching-an-existing-hyper-file)
6. [Incremental upsert](#incremental-upsert)
7. [Rolling-window refresh](#rolling-window-refresh)
8. [Reading a .hyper file](#reading-a-hyper-file)
9. [HyperFile context manager](#hyperfile-context-manager)
10. [Contract testing an extract](#contract-testing-an-extract)
11. [Detaching an extract](#detaching-an-extract)
12. [Building datasources from schema](#building-datasources-from-schema)

---

## What is a Hyper extract?

A `.hyper` file is Tableau's proprietary columnar extract format built on HyperDB — a fast in-process analytical database. It:

- **Decouples** visualisation from the live database, enabling offline viewing and fast queries
- **Stores** data as typed columns in one or more tables, grouped by schemas
- **Lives** inside a `.twbx` package under `Data/`, referenced as `filename="Data/name.hyper"` in the workbook XML
- **Requires** `tableauhyperapi` (Tableau's official Python library) or `pantab` (a faster DataFrame bridge) to read/write

The conventional schema name for Tableau extracts is `"Extract"` and the default table is `"Extract"`.

---

## Required dependencies

```bash
pip install "pytableau[hyper]"     # tableauhyperapi + pantab
pip install "pytableau[pandas]"    # pandas (for DataFrame operations)
```

Or both together:

```bash
pip install "pytableau[hyper,pandas]"
```

---

## Creating an extract from a DataFrame

```python
import pandas as pd
from pytableau import Workbook

# Open a template workbook that has a datasource configured
wb = Workbook.open("template.twbx")
ds = wb.datasources["Sales Data"]

# Load data
df = pd.read_csv("fresh_data.csv")

# Create the extract (writes .hyper file, attaches to datasource XML)
ds.create_extract(df, table="Extract")

# Save the packaged workbook (bundles the .hyper file)
wb.save_as("report_with_extract.twbx")
```

After `create()`:
- A `.hyper` file is written to `Data/<datasource-safe-name>.hyper` alongside the workbook
- The `<connection>` XML is updated to `class="hyper"` with the correct `filename`
- `<metadata-records>` are written to mirror the DataFrame schema

---

## Full refresh

Replace all rows in an existing extract:

```python
ds = wb.datasources["Sales Data"]
df = pd.read_csv("updated_data.csv")

# Replace all existing data
ds.refresh_extract(df, table="Extract")
```

This overwrites the `.hyper` file but preserves the XML metadata (connection attributes, metadata-records).

---

## Attaching an existing .hyper file

If you have a pre-built `.hyper` file and want to link it to a datasource:

```python
from pathlib import Path

ds.hyper.attach(ds, Path("prebuilt/sales_2025.hyper"))
```

pytableau:
1. Copies the file to `Data/` alongside the workbook (if not already there)
2. Updates the `<connection>` XML attributes
3. Sets `_hyper_path` on the datasource for subsequent operations

---

## Incremental upsert

The upsert pattern deletes rows matching `key_columns` and re-inserts the new data — effectively an update for existing rows and an insert for new ones.

```python
import pandas as pd
from pytableau import Workbook

wb = Workbook.open("report.twbx")
ds = wb.datasources["Sales Data"]

# New and updated rows
df_updates = pd.DataFrame({
    "order_id":  [1001, 1002, 9999],
    "region":    ["North", "South", "East"],
    "revenue":   [5000.0, 3200.0, 7800.0],
})

# DELETE rows where order_id matches, then INSERT all rows from df_updates
rows_written = ds.upsert_extract(df_updates, key_columns=["order_id"])
print(f"Wrote {rows_written} rows")

wb.save_as("report_updated.twbx")
```

**Append-only** (no key columns — pure INSERT):

```python
rows_written = ds.upsert_extract(df_new_rows)
```

### Low-level upsert via ExtractManager

```python
from pytableau.data.extract import ExtractManager

count = ExtractManager().upsert(
    ds,
    df,
    table="Extract",
    key_columns=["order_id", "product_id"],
)
```

---

## Rolling-window refresh

Keep only the most recent N days of data — delete old rows by date, then append new rows.

```python
from pytableau.data.extract import ExtractManager

ExtractManager().incremental_refresh(
    ds,
    df_new,
    mode="rolling",
    date_col="order_date",
    window_days=90,      # keep 90 days of history
    table="Extract",
)
```

This:
1. Deletes all rows where `order_date < today() - 90 days`
2. Appends all rows from `df_new`

---

## Reading a .hyper file

```python
from pytableau.data.bridge import HyperBridge
from pathlib import Path

bridge = HyperBridge(Path("Data/sales_data.hyper"))

# Schema — column names and Hyper types
schema = bridge.schema("Extract")
# → [{"name": "Region", "type": "TEXT"}, {"name": "Revenue", "type": "DOUBLE"}, ...]

# Row count
count = bridge.row_count("Extract")
print(f"{count:,} rows in extract")

# Read into DataFrame (requires pantab)
df = bridge.to_dataframe("Extract")
print(df.head())
```

### Type mapping: Hyper → pandas

| Hyper type | pandas dtype |
|---|---|
| `TEXT` / `VARCHAR` | `object` |
| `INT` / `SMALL_INT` | `int64` |
| `BIG_INT` | `int64` |
| `DOUBLE` | `float64` |
| `BOOL` | `bool` |
| `DATE` | `datetime64[ns]` |
| `TIMESTAMP` | `datetime64[ns]` |
| `NUMERIC` | `float64` |

---

## HyperFile context manager

`HyperFile` provides a higher-level context manager for complex extract operations:

```python
from pytableau.data.bridge import HyperFile
from pathlib import Path

with HyperFile(Path("Data/sales_data.hyper")) as hf:
    # Inspect
    tables = hf.list_tables()            # list of table names
    schema = hf.schema("Extract")
    count  = hf.row_count("Extract")

    # Rolling window refresh
    hf.rolling_window_refresh(
        df_new,
        date_col="order_date",
        window_days=30,
        table="Extract",
    )

    # Upsert
    deleted, inserted = hf.upsert(df_updates, key_cols=["id"])
    print(f"Deleted {deleted} rows, inserted {inserted} rows")
```

---

## Contract testing an extract

Verify that a datasource's `.hyper` file is consistent with its XML metadata:

```python
issues = ds.hyper.contract_test(ds)

if issues:
    for issue in issues:
        print(f"Contract violation: {issue}")
else:
    print("Extract is consistent with datasource metadata")
```

Checks performed:
1. Connection `class_` is `"hyper"`
2. `.hyper` file exists on disk
3. Schema column names match `metadata-records` local names

---

## Detaching an extract

Convert an extract-backed datasource back to a live-connection placeholder:

```python
ds.hyper.detach(ds)
# Sets connection class to "sqlserver" and clears filename/dbname/path/name/type attributes
```

---

## Building datasources from schema

### From a pandas DataFrame

```python
from pytableau.build import DatasourceBuilder
import pandas as pd

df = pd.read_csv("sales.csv")

# Infers columns from DataFrame dtypes
# Numeric → measure, object/bool/datetime → dimension
# Heuristic: columns named "id", "key", "region", etc. → forced dimension
builder = DatasourceBuilder.from_dataframe(df, caption="Sales Data")
```

### From an existing .hyper file

```python
builder = DatasourceBuilder.from_hyper("data/sales.hyper", caption="Sales Data")
# Reads schema via tableauhyperapi, maps Hyper types to Tableau types
```

### Type mapping: pandas dtype → Tableau DataType

| pandas dtype | DataType | Role default |
|---|---|---|
| `object` | `STRING` | `DIMENSION` |
| `bool` | `BOOLEAN` | `DIMENSION` |
| `int64` | `INTEGER` | `MEASURE` |
| `float64` | `REAL` | `MEASURE` |
| `datetime64` | `DATETIME` | `DIMENSION` |

Columns with heuristic dimension names (`id`, `key`, `code`, `name`, `category`, `region`, `state`, `country`, `city`, `zip`, `postal`, `status`, `group`, `segment`, `class`, `tier`, `level`, `flag`) are forced to `DIMENSION` regardless of dtype.
