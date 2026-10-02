# Build API

> For the unreleased 3.0 APIs and changed transaction/compatibility contracts, see [Workbook Engineering v3](Workbook-Engineering-v3).

Build complete Tableau workbooks programmatically — no Tableau Desktop required.

---

## Contents

1. [Overview](#overview)
2. [DatasourceBuilder](#datasourcebuilder)
3. [WorksheetBuilder](#worksheetbuilder)
4. [DashboardBuilder](#dashboardbuilder)
5. [from_spec() — YAML / JSON / dict](#from_spec--yaml--json--dict)
6. [YAML spec reference](#yaml-spec-reference)
7. [quick_chart() and quick_dashboard()](#quick_chart-and-quick_dashboard)
8. [Theme](#theme)
9. [Assembling into a Workbook](#assembling-into-a-workbook)

---

## Overview

The `build` module provides three fluent builder classes and a high-level spec loader:

```python
from pytableau.build import (
    DatasourceBuilder,
    WorksheetBuilder,
    DashboardBuilder,
    from_spec,
    quick_chart,
    quick_dashboard,
    Theme,
)
from pytableau.constants import DataType, Role
```

Each builder's `.build()` method returns an `lxml._Element` ready to insert into a workbook, or you can assemble via `Workbook` convenience methods.

---

## DatasourceBuilder

```python
ds = (
    DatasourceBuilder("Sales Data")
    .connection("hyper", dbname="Data/sales.hyper")
    .column("Region",     DataType.STRING,   Role.DIMENSION)
    .column("Revenue",    DataType.REAL,     Role.MEASURE)
    .column("Order Date", DataType.DATETIME, Role.DIMENSION)
    .column("Units",      DataType.INTEGER,  Role.MEASURE)
    .column("Is Returned",DataType.BOOLEAN,  Role.DIMENSION)
    .column("Internal ID",DataType.STRING,   Role.DIMENSION, hidden=True)
    .calculated_field(
        caption="Margin %",
        formula="(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])",
        datatype=DataType.REAL,
        role=Role.MEASURE,
    )
    .calculated_field(
        caption="YoY Growth",
        formula="(SUM([Revenue]) - LOOKUP(SUM([Revenue]), -1)) / ABS(LOOKUP(SUM([Revenue]), -1))",
        datatype=DataType.REAL,
        role=Role.MEASURE,
    )
    .build()    # → lxml._Element
)
```

### connection()

```python
# Hyper extract
builder.connection("hyper", dbname="Data/sales.hyper")

# Live SQL Server
builder.connection("sqlserver",
    server="prod-db.corp.com",
    dbname="analytics",
    username="svc_tableau",
)

# Snowflake
builder.connection("snowflake",
    server="myorg.snowflakecomputing.com",
    dbname="ANALYTICS",
    schema="PUBLIC",
    warehouse="COMPUTE_WH",
)
```

Any keyword argument is passed directly as an XML attribute on the `<connection>` element.

### column()

```python
builder.column(
    caption="Region",           # display name (required)
    datatype=DataType.STRING,   # DataType enum or string
    role=Role.DIMENSION,        # Role enum or string
    hidden=False,               # optional; hides from UI
)
```

DataType values: `STRING`, `INTEGER`, `REAL`, `BOOLEAN`, `DATE`, `DATETIME`

Role values: `DIMENSION`, `MEASURE`

Raises `DuplicateFieldError` if the same caption is added twice.

### calculated_field()

```python
builder.calculated_field(
    caption="Margin %",
    formula="(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])",
    datatype=DataType.REAL,     # default: REAL
    role=Role.MEASURE,          # default: MEASURE
)
```

### from_dataframe()

```python
import pandas as pd
from pytableau.build import DatasourceBuilder

df = pd.read_csv("sales.csv")
builder = DatasourceBuilder.from_dataframe(df, caption="Sales Data")
```

Infers columns from pandas dtypes with heuristics:
- `object` → `STRING, DIMENSION`
- `bool` → `BOOLEAN, DIMENSION`
- `int64` → `INTEGER, MEASURE`
- `float64` → `REAL, MEASURE`
- `datetime64` → `DATETIME, DIMENSION`
- Columns named `id`, `key`, `region`, `name`, etc. → forced to `DIMENSION`

### from_hyper()

```python
builder = DatasourceBuilder.from_hyper("data/sales.hyper", caption="Sales Data")
# Reads schema via tableauhyperapi; requires pytableau[hyper]
```

### .name property

```python
print(builder.name)   # → "hyper.sales_data" (internal XML name derived from connection + caption)
```

---

## WorksheetBuilder

```python
ws = (
    WorksheetBuilder("Revenue by Region")
    .datasource("hyper.sales_data")     # internal datasource name from DatasourceBuilder.name
    .mark_type("bar")                   # see mark types below
    .rows("Region")
    .columns("SUM(Revenue)")
    .color("Region")
    .size("SUM(Revenue)")
    .detail("Order ID")
    .tooltip("AVG(Revenue)")
    .label("SUM(Revenue)")
    .sort("Revenue", descending=True)
    .sort("Region", by="SUM(Revenue)", descending=False)
    .filter("Year", values=[2024, 2025])                   # categorical
    .filter("Revenue", minimum=1000, maximum=50000)         # range
    .filter("Is Returned", filter_type="categorical", values=[False])
    .title("Revenue by Region — {current year}")
    .build()    # → lxml._Element
)
```

### Shelf methods

All shelf methods accept a single field string and can be called multiple times:

```python
ws.rows("Region").rows("Category")           # multiple fields on Rows
ws.columns("SUM(Revenue)").columns("SUM(Profit)")
ws.color("Region")
ws.size("SUM(Revenue)")
ws.detail("Customer ID")
ws.tooltip("AVG(Profit)")
ws.label("SUM(Revenue)")
```

Shelf encoding is passed through as-is — use Tableau's field reference syntax:
- Dimension: `"Region"` or `"[Region]"`
- Aggregated measure: `"SUM(Revenue)"` or `"SUM([Revenue])"`
- Date part: `"YEAR(Order Date)"`

### Mark types

| String | Visualization |
|---|---|
| `"bar"` | Bar chart |
| `"line"` | Line chart |
| `"circle"` | Scatter plot |
| `"area"` | Area chart |
| `"square"` | Filled square marks |
| `"text"` | Text table |
| `"map"` | Map (geographic) |
| `"pie"` | Pie chart |
| `"gantt"` | Gantt bar |
| `"automatic"` | Tableau auto-selects (default) |

Also accepts `MarkType` enum values:

```python
from pytableau.constants import MarkType
ws.mark_type(MarkType.BAR)
```

### filter()

```python
# Categorical filter — keep only listed values
ws.filter("Region", values=["North", "South"])

# Range filter
ws.filter("Revenue", minimum=1000, maximum=50000)
ws.filter("Order Date", minimum="2024-01-01")   # ISO date string

# Explicit type
ws.filter("Status", filter_type="categorical", values=["Active"])
```

### sort()

```python
# Sort by the field itself (descending)
ws.sort("Revenue", descending=True)

# Sort by another measure
ws.sort("Region", by="SUM(Revenue)", descending=True)
```

---

## DashboardBuilder

```python
dash = (
    DashboardBuilder("Executive Summary", width=1200, height=800)
    .sheet("Revenue by Region", x=0,   y=0,   w=600, h=400)
    .sheet("Trend Over Time",   x=600, y=0,   w=600, h=400)
    .sheet("Top Products",      x=0,   y=400, w=600, h=400)
    .text("Data as of today",   x=600, y=400, w=600, h=400)
    .action("filter",
            source="Revenue by Region",
            target="Trend Over Time",
            field="Region",
            name="Filter by Region")
    .action("highlight",
            source="Top Products",
            target="Revenue by Region")
    .phone_layout([
        ("Revenue by Region", 0,   0,   320, 400),
        ("Top Products",      0,   400, 320, 400),
    ])
    .tablet_layout([
        ("Revenue by Region", 0,   0,   768, 500),
        ("Trend Over Time",   0,   500, 768, 500),
    ])
    .build()    # → lxml._Element
)
```

### sheet() and text()

```python
# Add a worksheet zone
dash.sheet("Worksheet Name", x=0, y=0, w=600, h=400)

# Add a text zone
dash.text("Explanatory text here", x=600, y=0, w=600, h=400, name="Annotation")
```

Coordinates are in pixels from the top-left corner of the dashboard.

### action()

```python
dash.action(
    "filter",                        # "filter", "highlight", or "url"
    source="Revenue by Region",      # source worksheet name
    target="Trend Over Time",        # target worksheet name
    field="Region",                  # optional field to filter on
    name="My Filter Action",         # optional display name (auto-generated if omitted)
)
```

### phone_layout() / tablet_layout()

Define responsive layouts for mobile devices:

```python
dash.phone_layout([
    ("Worksheet Name", x, y, w, h),
    ...
])
```

Each tuple: `(worksheet_name: str, x: int, y: int, w: int, h: int)`.

---

## from_spec() — YAML / JSON / dict

```python
from pytableau.build import from_spec

# From a YAML file
wb = from_spec("workbook_spec.yml")

# From a JSON file
wb = from_spec("workbook_spec.json")

# From a Python dict
wb = from_spec({
    "datasources": [...],
    "worksheets":  [...],
    "dashboards":  [...],
})

# From a YAML string
wb = from_spec("""
datasources:
  - caption: Sales Data
    ...
""")

wb.save_as("output.twbx")
```

---

## YAML spec reference

```yaml
version: "2024.3"   # optional; Tableau version string

datasources:
  - caption: Sales Data
    # connection: omit "class" key to default to "hyper"
    connection:
      class: hyper            # or sqlserver, postgres, snowflake, etc.
      dbname: Data/sales.hyper
    columns:
      - {caption: Region,      datatype: string,   role: dimension}
      - {caption: Revenue,     datatype: real,     role: measure}
      - {caption: Order Date,  datatype: datetime, role: dimension}
      - {caption: Internal ID, datatype: string,   role: dimension, hidden: true}
    calculated_fields:
      - caption: Margin %
        formula: "(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])"
        datatype: real       # default: real
        role: measure        # default: measure

worksheets:
  - name: Revenue by Region
    datasource: Sales Data        # must match a datasource caption above
    mark_type: bar                # or mark: bar
    rows: [Region]                # single string or list
    columns: [SUM(Revenue)]       # or cols:
    color: Region
    size: SUM(Revenue)
    detail: Order ID
    tooltip: AVG(Revenue)
    label: SUM(Revenue)
    title: "Revenue by Region"
    sort:
      - field: Revenue
        descending: true
      - {field: Region, by: SUM(Revenue), desc: true}
    filters:
      - {field: Year,    values: [2024, 2025]}
      - {field: Revenue, minimum: 1000, maximum: 50000}
      - {field: Region,  filter_type: categorical, values: [North, South]}

dashboards:
  - name: Executive Summary
    width: 1200
    height: 800
    zones:
      - {worksheet: Revenue by Region, x: 0,   y: 0,   w: 600, h: 400}
      - {worksheet: Trend Over Time,   x: 600, y: 0,   w: 600, h: 400}
      - {text: "Data as of today",     x: 0,   y: 400, w: 1200, h: 50}
    actions:
      - {type: filter, source: Revenue by Region, target: Trend Over Time, field: Region}
      - {type: highlight, source: Trend Over Time, target: Revenue by Region}
    phone_layout:
      - {worksheet: Revenue by Region, x: 0, y:   0, w: 320, h: 400}
      - {worksheet: Trend Over Time,   x: 0, y: 400, w: 320, h: 400}
    tablet_layout:
      - {worksheet: Revenue by Region, x: 0, y:   0, w: 768, h: 500}
      - {worksheet: Trend Over Time,   x: 0, y: 500, w: 768, h: 500}
```

Supported `datatype` aliases: `string`/`str`/`text`, `integer`/`int`, `real`/`float`/`double`/`number`, `boolean`/`bool`, `date`, `datetime`.

Supported `role` aliases: `dimension`, `measure`/`meas`.

---

## quick_chart() and quick_dashboard()

One-liner shortcuts for common patterns:

```python
from pytableau.build import quick_chart, quick_dashboard
import pandas as pd

df = pd.read_csv("sales.csv")

# Single-sheet workbook
wb = quick_chart(
    df,
    title="Q4 Revenue",
    mark_type="bar",
    dimension="Region",
    measure="Revenue",
    color="Region",       # optional
    size="Revenue",       # optional
)
wb.save_as("q4_chart.twbx")

# Multi-sheet dashboard
wb = quick_dashboard(
    caption="Sales Data",
    worksheets=[
        {
            "name": "Revenue by Region",
            "chart_type": "bar",
            "dimension": "Region",
            "measure": "Revenue",
            "color": "Region",
        },
        {
            "name": "Profit Trend",
            "chart_type": "line",
            "dimension": "Order Date",
            "measure": "Profit",
        },
    ],
    dashboard_name="Sales Dashboard",
    width=1200,
    height=800,
    # Optional: override column definitions shared across all sheets
    columns=[
        ("Region",     "string", "dimension"),
        ("Revenue",    "real",   "measure"),
        ("Profit",     "real",   "measure"),
        ("Order Date", "datetime", "dimension"),
    ],
)
wb.save_as("dashboard.twbx")
```

---

## Theme

Apply a consistent font and colour palette to a workbook:

```python
from pytableau.build import Theme

theme = Theme(
    font_family="Tableau Book",
    font_size=10,
    title_font_family="Tableau Bold",
    title_font_size=14,
    colors=["#1F77B4", "#FF7F0E", "#2CA02C", "#D62728", "#9467BD"],
    palette_name="Corporate",
)

wb.apply_theme(theme)
wb.save_as("themed_report.twbx")
```

`apply_theme()` writes a `<preferences>` block with `<format>` and `<color-palette>` elements into the workbook XML.

---

## Assembling into a Workbook

```python
from pytableau.core.workbook import Workbook
from pytableau.build import DatasourceBuilder, WorksheetBuilder, DashboardBuilder
from pytableau.constants import DataType, Role

# Build each component
ds_builder = (
    DatasourceBuilder("Sales Data")
    .connection("hyper", dbname="Data/sales.hyper")
    .column("Region", DataType.STRING, Role.DIMENSION)
    .column("Revenue", DataType.REAL, Role.MEASURE)
)

ws_builder = (
    WorksheetBuilder("Revenue by Region")
    .datasource(ds_builder.name)
    .mark_type("bar")
    .rows("Region")
    .columns("SUM(Revenue)")
)

dash_builder = (
    DashboardBuilder("Executive Summary")
    .sheet("Revenue by Region", x=0, y=0, w=1200, h=800)
)

# Assemble
wb = Workbook.new()
wb.add_datasource(ds_builder)
wb.add_worksheet(ws_builder)
wb.add_dashboard(dash_builder)
wb.save_as("output.twbx")
```

`add_datasource()`, `add_worksheet()`, `add_dashboard()` accept either a builder instance or a raw `lxml._Element` (from `.build()`).
