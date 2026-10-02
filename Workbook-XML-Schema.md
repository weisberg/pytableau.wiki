# Workbook XML Schema

A reference for the internal XML structure of a Tableau `.twb` file. Understanding this schema is essential when reading raw nodes, writing fixers, or debugging unexpected pytableau behaviour.

---

## Contents

1. [Top-level structure](#top-level-structure)
2. [`<preferences>`](#preferences)
3. [`<datasources>`](#datasources)
4. [`<worksheets>`](#worksheets)
5. [`<dashboards>`](#dashboards)
6. [Version evolution](#version-evolution)
7. [Accessing raw XML with pytableau](#accessing-raw-xml-with-pytableau)
8. [XPath quick reference](#xpath-quick-reference)

---

## Top-level structure

```xml
<?xml version='1.0' encoding='utf-8' ?>
<workbook
    source-build="20243.24.0912.0921"
    source-platform="mac"
    version="21.4"
    xmlns:user="http://www.tableausoftware.com/xml/user">

  <preferences> ... </preferences>
  <datasources> ... </datasources>
  <worksheets> ... </worksheets>
  <dashboards> ... </dashboards>
  <windows> ... </windows>

</workbook>
```

| Attribute | Meaning |
|---|---|
| `source-build` | Tableau Desktop version that last saved the file (e.g. `"20243.24.0912.0921"`; the release prefix is `20243`) |
| `source-platform` | `"mac"` or `"win"` |
| `version` | Internal schema version number (e.g. `"21.4"`) — not the Desktop release year |

---

## `<preferences>`

Stores font and colour theme settings applied to the workbook.

```xml
<preferences>
  <color-palette name="Custom" type="regular">
    <color>#1F77B4</color>
    <color>#FF7F0E</color>
  </color-palette>
  <format attr="font-family" scope="all"    value="Tableau Book" />
  <format attr="font-size"   scope="all"    value="10" />
  <format attr="font-family" scope="titles" value="Tableau Bold" />
</preferences>
```

pytableau writes this via `wb.apply_theme(theme)`.

---

## `<datasources>`

Contains one `<datasource>` element per datasource plus a special `"Parameters"` datasource.

### `<datasource>`

```xml
<datasource
    name="federated.1a2b3c4d"
    caption="Sales Data"
    inline="true">

  <connection ... />
  <column ... />
  <column ... />
  <metadata-records> ... </metadata-records>
  <groups> ... </groups>
  <sets> ... </sets>

</datasource>
```

| Attribute | Meaning |
|---|---|
| `name` | Internal identifier used in shelf references; format `"federated.<hash>"` for live, `"hyper.<slug>"` for extracts |
| `caption` | Human-readable display name shown in the UI |
| `inline` | `"true"` for embedded datasources (most common) |

### `<connection>` — live database

```xml
<connection
    class="sqlserver"
    server="prod-db.corp.com"
    dbname="analytics"
    username="svc_tableau"
    port="1433"
    authentication="sspi" />
```

```xml
<connection
    class="postgres"
    server="pg.corp.com"
    dbname="warehouse"
    username="readonly"
    port="5432" />
```

Common `class` values: `sqlserver`, `postgres`, `mysql`, `snowflake`, `bigquery`, `redshift`, `oracle`, `athena`, `databricks`.

### `<connection>` — Hyper extract

```xml
<connection
    class="hyper"
    dbname="sales_data.hyper"
    filename="Data/sales_data.hyper"
    server=""
    port="" />
```

### `<column>` — data column

```xml
<column
    name="[Region]"
    caption="Region"
    datatype="string"
    role="dimension"
    type="nominal" />

<column
    name="[Revenue]"
    caption="Revenue"
    datatype="real"
    role="measure"
    type="quantitative" />
```

| Attribute | Values |
|---|---|
| `name` | Bracketed internal name: `[Field Name]` |
| `caption` | Display name shown in the UI |
| `datatype` | `string`, `integer`, `real`, `boolean`, `date`, `datetime` |
| `role` | `dimension`, `measure` |
| `type` | `nominal` (discrete dim), `ordinal` (ordered dim), `quantitative` (continuous measure) |
| `hidden` | `"true"` if hidden from the UI |

### `<column>` — calculated field

```xml
<column
    name="[Calculation_123456789]"
    caption="Margin %"
    datatype="real"
    role="measure"
    type="quantitative">
  <calculation class="tableau" formula="(SUM([Revenue]) - SUM([Cost])) / SUM([Revenue])" />
</column>
```

The `name` for calculated fields is an auto-generated `[Calculation_<timestamp>]` internal identifier. The `caption` is what users see. pytableau's `field.name` returns the bracketed internal name; `field.caption` returns the display name.

### `<metadata-records>` — extract column metadata

Present when a datasource has a Hyper extract. Stores per-column type information that Tableau uses to render the viz without querying the extract.

```xml
<metadata-records>
  <metadata-record class="column">
    <remote-name>Region</remote-name>
    <remote-type>129</remote-type>     <!-- 129 = string/text -->
    <local-name>[Region]</local-name>
    <parent-name>[Extract]</parent-name>
    <remote-alias>Region</remote-alias>
    <ordinal>1</ordinal>
    <local-type>string</local-type>
    <aggregation>Count</aggregation>
    <approx-count>5</approx-count>
    <contains-null>false</contains-null>
  </metadata-record>
</metadata-records>
```

### Parameters datasource

Parameters are stored as a special datasource with `name="Parameters"`:

```xml
<datasource name="Parameters" caption="Parameters" inline="true">
  <column
      name="[Year Filter]"
      caption="Year Filter"
      datatype="integer"
      role="measure"
      type="quantitative"
      param-domain-type="range"
      value="2024">
    <range granularity="1" low="2020" high="2025" />
  </column>
</datasource>
```

`param-domain-type` values: `"range"`, `"list"`, `"all"` (any value).

---

## `<worksheets>`

Contains one `<worksheet>` element per sheet tab.

```xml
<worksheets>
  <worksheet name="Revenue by Region">
    <table>
      <view>
        <datasource-dependencies datasource="federated.1a2b3c4d">
          <column name="[Region]" />
          <column name="[Revenue]" />
        </datasource-dependencies>
        <datasources>
          <datasource caption="Sales Data" name="federated.1a2b3c4d" />
        </datasources>
      </view>
      <style>
        <style-rule element="mark">
          <encoding attr="color" field="[federated.1a2b3c4d].[Region]" type="palette" />
        </style-rule>
      </style>
      <panes>
        <pane>
          <mark class="Bar" />
          <encodings>
            <rows>
              <field>[federated.1a2b3c4d].[Region]</field>
            </rows>
            <columns>
              <field>SUM([federated.1a2b3c4d].[Revenue])</field>
            </columns>
            <color>
              <field>[federated.1a2b3c4d].[Region]</field>
            </color>
          </encodings>
        </pane>
      </panes>
      <rows>[federated.1a2b3c4d].[Region]</rows>
      <cols>SUM([federated.1a2b3c4d].[Revenue])</cols>
    </table>
  </worksheet>
</worksheets>
```

### Shelf encoding

Fields on shelves are encoded as fully-qualified names: `[datasource-name].[field-name]` or `AGG([datasource-name].[field-name])`.

- **Dimensions:** `[federated.abc].[Region]`
- **Measures:** `SUM([federated.abc].[Revenue])`
- **LOD expressions:** `{FIXED [federated.abc].[Region] : SUM([federated.abc].[Sales])}`

### `<filters>`

```xml
<filters>
  <filter class="categorical" field="[federated.abc].[Region]">
    <groupfilter function="member" level="[Region]">
      <groupfilter function="union">
        <groupfilter function="level-members" level="[Region]" />
      </groupfilter>
    </groupfilter>
  </filter>
  <filter class="range" field="[federated.abc].[Revenue]">
    <min>1000</min>
    <max>50000</max>
  </filter>
</filters>
```

### `<sorts>`

```xml
<sorts>
  <sort class="measure" direction="DESC"
        field="[federated.abc].[Revenue]"
        using="[federated.abc].[Revenue]" />
</sorts>
```

---

## `<dashboards>`

```xml
<dashboards>
  <dashboard name="Executive Summary">
    <size maxwidth="1200" minwidth="1200" maxheight="800" minheight="800" />
    <zones>
      <zone type="layout-basic" x="0" y="0" w="1200" h="800">
        <zone type="sheet" name="Revenue by Region" x="0"   y="0"   w="600" h="800" />
        <zone type="sheet" name="Trend Over Time"   x="600" y="0"   w="600" h="800" />
      </zone>
    </zones>
    <devicelayouts>
      <devicelayout name="phone">
        <zones>
          <zone type="sheet" name="Revenue by Region" x="0" y="0" w="320" h="600" />
        </zones>
      </devicelayout>
    </devicelayouts>
    <actions>
      <action type="filter"
              source-sheet="Revenue by Region"
              target-sheet="Trend Over Time"
              field="[federated.abc].[Region]"
              name="Filter Region" />
    </actions>
  </dashboard>
</dashboards>
```

### Zone types

| `type` | Meaning |
|---|---|
| `sheet` | A worksheet embedded in the dashboard |
| `text` | A text object |
| `blank` | Empty padding zone |
| `layout-basic` | Container zone (wraps other zones) |
| `layout-flow` | Tiled/floating layout container |
| `filter` | A filter control zone |
| `legend` | A colour/size legend |

---

## Version Evolution

| Tableau Release | `source-build` example | `version` |
|---|---|---|
| 2022.4 | `2022.4.0` | `18.1` |
| 2023.1 | `2023.1.0` | `18.1` |
| 2023.3 | `2023.3.0` | `20.2` |
| 2024.1 | `2024.1.0` | `21.3` |
| 2024.3 | `2024.3.0` | `21.4` |
| 2025.1 | `2025.1.0` | `21.4` |

The internal `version` attribute changes infrequently; the `source-build` is the reliable version signal. pytableau reads `source-build` via `wb.version`.

---

## Accessing Raw XML with pytableau

```python
from pytableau import Workbook
from lxml import etree

wb = Workbook.open("report.twb")

# Root <workbook> element
root = wb.xml_root
print(root.tag)                            # "workbook"
print(root.attrib["source-build"])         # "2024.3.0"

# All datasource elements
for ds_node in root.findall("datasources/datasource"):
    print(ds_node.attrib.get("caption"))

# Via object model — access the underlying lxml node
for ds in wb.datasources:
    print(ds.xml_node.attrib)
    for field in ds.all_fields:
        print("  ", field.xml_node.attrib)
        calc = field.xml_node.find("calculation")
        if calc is not None:
            print("    formula:", calc.attrib.get("formula"))

# Mutate raw XML (escape hatch)
prefs = root.find("preferences")
if prefs is None:
    prefs = etree.SubElement(root, "preferences")
fmt = etree.SubElement(prefs, "format")
fmt.attrib["attr"] = "font-family"
fmt.attrib["scope"] = "all"
fmt.attrib["value"] = "Arial"

wb.save_as("modified.twb")
```

---

## XPath Quick Reference

Useful XPath expressions for navigating Tableau workbook XML with lxml:

```python
root = wb.xml_root

# All datasources
root.findall("datasources/datasource")

# Datasource by caption
root.findall("datasources/datasource[@caption='Sales Data']")

# All columns across all datasources
root.findall("datasources/datasource/column")

# Only calculated fields (have a <calculation> child)
root.findall("datasources/datasource/column[calculation]")

# All worksheets
root.findall("worksheets/worksheet")

# Worksheet by name
root.findall("worksheets/worksheet[@name='Revenue by Region']")

# All dashboards
root.findall("dashboards/dashboard")

# All zones in a dashboard
root.findall("dashboards/dashboard/zones//zone[@type='sheet']")

# Parameters datasource
root.find("datasources/datasource[@name='Parameters']")
```
