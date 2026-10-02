# Tableau File Formats

A reference to every file format you encounter when working with Tableau workbooks and how pytableau handles each one.

---

## Contents

1. [`.twb` — Plain-text XML Workbook](#twb--plain-text-xml-workbook)
2. [`.twbx` — Packaged Workbook (ZIP)](#twbx--packaged-workbook-zip)
3. [`.hyper` — Extract Format](#hyper--extract-format)
4. [`.tds` / `.tdsx` — Datasource Files](#tds--tdsx--datasource-files)
5. [Format Comparison Table](#format-comparison-table)
6. [How pytableau Handles Each Format](#how-pytableau-handles-each-format)
7. [Inspecting a `.twbx` with Python](#inspecting-a-twbx-with-python)
8. [Common Pitfalls](#common-pitfalls)

---

## `.twb` — Plain-text XML Workbook

A `.twb` file is Tableau's native workbook format. It is **plain-text UTF-8 XML** — you can open it in any text editor or diff it with `git diff`. Tableau Desktop writes `.twb` with indented XML, making it friendly for version control.

### What a `.twb` contains

- **Datasource definitions** — connection strings, calculated fields, parameters, groups, sets, hierarchies, field metadata
- **Worksheet definitions** — shelf configurations, mark types, filters, sorts, formatting
- **Dashboard definitions** — zone layout, actions, device layouts
- **Preferences** — font and colour theme settings
- **Windows** — last-opened tab state (safe to ignore programmatically)

### When to use `.twb`

- Source control (Git): `.twb` diffs cleanly; `.twbx` does not
- When data lives in a live database (no extract to bundle)
- Scripted automation — easy to read and mutate with lxml

### Typical size

A simple workbook is 10–50 KB. Complex workbooks with many calculated fields and layouts can reach 500 KB+.

---

## `.twbx` — Packaged Workbook (ZIP)

A `.twbx` is a **ZIP archive** containing a `.twb` and any data files needed to open it offline.

### Internal ZIP structure

```
report.twbx
├── report.twb              ← the workbook XML (same format as .twb)
└── Data/
    ├── sales_data.hyper    ← Hyper extract(s)
    └── lookup_table.hyper
Image/
    └── logo.png            ← embedded images
```

### Key points

- The `.twb` inside is identical in format to a standalone `.twb` — pytableau reads it the same way
- `Data/` directory holds `.hyper` extract files; paths in the XML use `filename="Data/file.hyper"`
- `Image/` directory holds embedded images referenced in dashboards
- ZIP uses DEFLATE compression; you can inspect with any ZIP tool

### Inspecting a `.twbx` manually

```bash
unzip -l report.twbx          # list contents
unzip report.twbx -d report/  # extract to directory
```

### With pytableau

```python
from pytableau import Workbook
from pytableau.package.assets import list_assets, extract_asset, add_asset

# Open transparently — pytableau detects twb vs twbx automatically
wb = Workbook.open("report.twbx")

# List all assets (images, extracts) inside the package
assets = list_assets("report.twbx")
for asset in assets:
    print(asset.name, asset.size, asset.is_image)

# Extract a specific asset to disk
path = extract_asset("report.twbx", "Data/sales_data.hyper", output_dir="/tmp/")

# Add an image asset
add_asset("report.twbx", "company_logo.png", dest_name="Image/logo.png")
```

---

## `.hyper` — Extract Format

A `.hyper` file is Tableau's proprietary **columnar extract format** based on HyperDB — a fast in-process analytical database. It is **binary and not human-readable**; you need `tableauhyperapi` or `pantab` to read or write it.

### Key characteristics

- Columnar storage optimised for Tableau query patterns
- Supports multiple tables and schemas within one file
- Extracts decouple visualisation from the live database — offline viewing, fast queries
- Tableau Desktop creates/refreshes these; pytableau gives you the same capability in Python

### Structure inside

A `.hyper` file contains one or more **schemas** (namespaces), each with one or more **tables**. The conventional schema for Tableau extracts is `"Extract"` and the default table name is `"Extract"`:

```
sales_data.hyper
└── schema: "Extract"
    └── table: "Extract"
        ├── column: Region (TEXT)
        ├── column: Revenue (DOUBLE)
        └── column: Order Date (DATE)
```

### Reading with pytableau

```python
from pytableau.data.bridge import HyperBridge
from pathlib import Path

bridge = HyperBridge(Path("Data/sales_data.hyper"))

# Schema of the Extract table
schema = bridge.schema("Extract")
# → [{"name": "Region", "type": "TEXT"}, {"name": "Revenue", "type": "DOUBLE"}, ...]

# Row count
count = bridge.row_count("Extract")

# Read as DataFrame (requires pantab)
df = bridge.to_dataframe("Extract")
```

### Writing with pytableau

```python
import pandas as pd
from pytableau import Workbook

wb = Workbook.open("template.twbx")
ds = wb.datasources["Sales Data"]
df = pd.read_csv("fresh_data.csv")

# Create extract (full replace)
ds.create_extract(df)

# Incremental upsert (DELETE matching rows + INSERT)
ds.upsert_extract(df, key_columns=["order_id"])

wb.save_as("refreshed.twbx")
```

---

## `.tds` / `.tdsx` — Datasource Files

`.tds` (Tableau Data Source) and `.tdsx` (packaged) contain a **single datasource definition** without worksheet or dashboard content. They are datasource-only variants of `.twb`/`.twbx`.

pytableau does not have a dedicated `TdsFile` class, but you can open a `.tds` as a workbook XML fragment with lxml directly, or extract the `<datasource>` element from a workbook:

```python
from pytableau import Workbook

# A .tds is just a datasource XML — open its containing workbook instead
wb = Workbook.open("workbook.twb")
ds = wb.datasources["Sales Data"]

# Access the raw lxml element
xml_node = ds.xml_node
```

---

## Format Comparison Table

| Extension | Type | Human-readable | Contains data | pytableau class |
|---|---|---|---|---|
| `.twb` | XML workbook | ✅ Yes | ❌ No | `Workbook` |
| `.twbx` | ZIP package | ❌ No (ZIP) | ✅ Yes (.hyper inside) | `Workbook` + `PackageManager` |
| `.hyper` | Binary columnar | ❌ No | ✅ Yes | `HyperBridge` / `HyperFile` |
| `.tds` | XML datasource | ✅ Yes | ❌ No | raw lxml |
| `.tdsx` | ZIP datasource | ❌ No (ZIP) | ✅ Yes | raw lxml + zipfile |

---

## How pytableau Handles Each Format

### Auto-detection

`Workbook.open()` checks the file extension:

```python
wb = Workbook.open("report.twb")   # reads XML directly
wb = Workbook.open("report.twbx")  # unzips, finds .twb inside, reads it
```

Under the hood, `.twbx` handling uses `pytableau.package.manager.PackageManager`, which:
1. Unzips the archive to a temporary directory
2. Locates the `.twb` file inside
3. Passes it to the XML engine
4. On `save_as()`, re-packages everything (`.twb` + `Data/` + `Image/`) into a new ZIP

### Saving

```python
wb.save()                    # overwrite in-place (same format as opened)
wb.save_as("out.twb")        # force TWB (drops extract if present)
wb.save_as("out.twbx")       # force TWBX (packages extract if any datasource has one)
```

---

## Inspecting a `.twbx` with Python

You can inspect a `.twbx` directly with Python's stdlib `zipfile` without pytableau:

```python
import zipfile

with zipfile.ZipFile("report.twbx") as zf:
    # List all files
    for name in zf.namelist():
        info = zf.getinfo(name)
        print(f"{name:50s}  {info.file_size:>10,} bytes")

    # Read the embedded TWB XML
    twb_name = next(n for n in zf.namelist() if n.endswith(".twb"))
    xml_bytes = zf.read(twb_name)
    print(xml_bytes[:500].decode("utf-8"))

    # Extract the hyper file
    zf.extract("Data/sales_data.hyper", path="/tmp/")
```

---

## Common Pitfalls

### Saving a `.twbx` without an extract
If you open a `.twbx` and call `save_as("output.twb")`, the extract data is dropped. The resulting `.twb` will reference a `.hyper` file that doesn't exist alongside it. Always match your output format to your intent.

### Encoding
Tableau always writes `.twb` files as UTF-8. When reading with lxml, use `encoding="utf-8"` or let lxml auto-detect from the XML declaration.

### The `.twb` inside a `.twbx` has a relative path
Inside a `.twbx`, connections reference extracts with `filename="Data/file.hyper"`. pytableau resolves this relative path against the active TWB directory in the extracted package; for the usual root-level TWB, that is the ZIP root. Nested TWBs can have their own adjacent Data directory.

### Tableau version attributes
The `<workbook>` root element has `source-build` (e.g. `"20243.24.0912.0921"`) and `version` (e.g. `"21.4"`) attributes. The `version` is a Tableau-internal schema version number, not the Desktop release year. pytableau exposes `wb.version` as a normalized release such as `"2024.3"`, rather than the complete build string. Patch build timestamps vary; the release is encoded by the leading `20243`.

### Large `.twbx` files
For very large `.twbx` files (>100 MB), extraction to a temp directory can be slow. Consider using `extract_asset()` to pull out only the `.hyper` file you need rather than unpacking the whole archive.
