# Visualization XML Reference

How Tableau encodes marks, shelves, encodings, filters, formatting, tooltips, and dashboard layout directly in the `.twb` XML.

All patterns in this page are derived from the real-world sample workbooks in `sample_workbooks/`.

---

## Contents

1. [Field reference syntax](#field-reference-syntax)
2. [Mark types](#mark-types)
3. [Rows and columns shelves](#rows-and-columns-shelves)
4. [Encodings (color, size, label, tooltip, detail)](#encodings)
5. [Filters](#filters)
6. [Sorting](#sorting)
7. [Panes and multi-pane (dual-axis) layouts](#panes-and-multi-pane-layouts)
8. [Style rules and formatting](#style-rules-and-formatting)
9. [Customized tooltips and labels](#customized-tooltips-and-labels)
10. [Axes](#axes)
11. [Annotations](#annotations)
12. [Dashboard zones](#dashboard-zones)
13. [Dashboard actions](#dashboard-actions)
14. [Color palettes](#color-palettes)
15. [Composition rules — how the pieces fit together](#composition-rules)
16. [Reading and mutating with pytableau](#reading-and-mutating-with-pytableau)

---

## Field reference syntax

Every field in a shelf, encoding, or filter is referenced with a structured string:

```
[datasource_alias].[aggregation:field_name:data_type]
```

**Aggregation prefixes:**

| Prefix | Meaning |
|---|---|
| `sum` | SUM() |
| `avg` | AVG() |
| `cnt` | COUNT() |
| `pcto` | PERCENTILE() |
| `usr` | User-defined calculated field |
| `none` | No aggregation (dimension) |
| `attr` | ATTR() |
| `tyr` | Year truncation |
| `tmn` | Month truncation |
| `my` | Month-year |
| `yr` | Year discrete |

**Data type suffixes:**

| Suffix | Type |
|---|---|
| `qk` | Quantitative (measure) |
| `nk` | Nominal (string dimension) |
| `ok` | Ordinal (date or ordered dimension) |

**Examples from sample workbooks:**

```
[federated.0mvx...].[sum:Revenue:qk]        -- SUM of a measure
[federated.0mvx...].[none:Region:nk]         -- dimension
[federated.0mvx...].[none:Order Date:ok]     -- date dimension (no aggregation)
[federated.0mvx...].[tyr:Order Date:ok]      -- year truncation of a date
[federated.0mvx...].[usr:Margin %_123:qk]   -- user-defined calculated field
```

---

## Mark types

The `<mark>` element inside each `<pane>` sets the visualization type via its `class` attribute.

```xml
<mark class='Bar' />
<mark class='Line' />
<mark class='Area' />
<mark class='Circle' />
<mark class='Pie' />
<mark class='Shape' />
<mark class='GanttBar' />
<mark class='Multipolygon' />   <!-- geographic map -->
<mark class='Automatic' />      <!-- Tableau auto-selects -->
```

The `<mark>` element sits inside a `<pane>`:

```xml
<pane>
  <view>
    <breakdown value='auto' />
  </view>
  <mark class='Bar' />
</pane>
```

Mark scaling can be disabled (common for map visualizations):

```xml
<mark-sizing mark-sizing-setting='marks-scaling-off' />
```

---

## Rows and columns shelves

`<rows>` and `<cols>` define what's on the Rows and Columns shelves. Each element holds one or more field references joined with `+` for multiple fields:

**Single field:**
```xml
<rows>[federated.abc].[sum:Revenue:qk]</rows>
<cols>[federated.abc].[none:Region:nk]</cols>
```

**Multiple fields (compound expression):**
```xml
<rows>([federated.abc].[sum:Revenue:qk] + [federated.abc].[usr:Budget:qk])</rows>
```

**Date on columns:**
```xml
<cols>[federated.abc].[none:Order Date:ok]</cols>
```

**Geographic fields (map):**
```xml
<rows>[federated.abc].[Latitude (generated)]</rows>
<cols>[federated.abc].[Longitude (generated)]</cols>
```

Read shelf values with pytableau:
```python
ws = wb.worksheets["Revenue by Region"]
rows_text = ws.xml_node.findtext("table/view/rows") or ""
cols_text = ws.xml_node.findtext("table/view/cols") or ""
```

---

## Encodings

The `<encodings>` element lives inside a `<pane>` and maps data fields to visual channels.

```xml
<encodings>
  <color   column='[federated.abc].[none:Region:nk]' />
  <size    column='[federated.abc].[sum:Revenue:qk]' />
  <label   column='[federated.abc].[sum:Revenue:qk]' />
  <tooltip column='[federated.abc].[avg:Profit:qk]' />
  <detail  column='[federated.abc].[none:Customer ID:nk]' />
  <text    column='[federated.abc].[sum:Revenue:qk]' />     <!-- text table -->
  <shape   column='[federated.abc].[none:Category:nk]' />
  <geometry column='[federated.abc].[Geometry (generated)]' />  <!-- map -->
  <lod     column='[federated.abc].[none:Region:nk]' />
</encodings>
```

Multiple tooltip fields are stacked as sibling elements:

```xml
<encodings>
  <tooltip column='[federated.abc].[attr:Segment:nk]' />
  <tooltip column='[federated.abc].[sum:Revenue:qk]' />
  <tooltip column='[federated.abc].[avg:Profit:qk]' />
</encodings>
```

**Discrete color mapping (explicit palette assignment):**

```xml
<encoding attr='color' field='[none:Department:nk]' type='palette'>
  <map to='#c11c2f'>
    <bucket>&quot;Cardiology&quot;</bucket>
  </map>
  <map to='#4e79a7'>
    <bucket>&quot;Oncology&quot;</bucket>
  </map>
  <map to='#f28e2b'>
    <bucket>&quot;Orthopedics&quot;</bucket>
  </map>
</encoding>
```

Read encodings with pytableau:
```python
from lxml import etree

ws = wb.worksheets["Revenue by Region"]
for pane in ws.xml_node.findall(".//pane"):
    for enc in pane.findall("encodings/*"):
        print(f"{enc.tag}: {enc.get('column')}")
```

---

## Filters

Filters appear in the `<table>` → `<view>` → `<filter>` hierarchy.

### Quantitative (range) filter

```xml
<filter class='quantitative'
        column='[federated.abc].[none:Order Date:qk]'
        context='true'
        included-values='in-range'>
  <min>#2024-01-01#</min>
  <max>#2024-12-31#</max>
</filter>
```

Date values use `#YYYY-MM-DD#` syntax. For numeric ranges:

```xml
<filter class='quantitative'
        column='[federated.abc].[sum:Revenue:qk]'
        included-values='in-range'>
  <min>1000</min>
  <max>50000</max>
</filter>
```

### Categorical filter (member enumeration)

```xml
<filter class='categorical'
        column='[federated.abc].[yr:Order Date:ok]'>
  <groupfilter
      function='member'
      level='[yr:Order Date:ok]'
      member='2024'
      user:ui-domain='database'
      user:ui-enumeration='inclusive'
      user:ui-marker='enumerate' />
</filter>
```

For multiple values, multiple `<groupfilter>` elements are wrapped in a function:

```xml
<filter class='categorical'
        column='[federated.abc].[none:Region:nk]'>
  <groupfilter function='union' user:ui-marker='enumerate'>
    <groupfilter function='member' level='[none:Region:nk]' member='North' />
    <groupfilter function='member' level='[none:Region:nk]' member='South' />
  </groupfilter>
</filter>
```

Read filters with pytableau:
```python
ws = wb.worksheets["Revenue by Region"]
for f in ws.xml_node.findall(".//filter"):
    cls = f.get("class")
    col = f.get("column")
    print(f"[{cls}] {col}")
    if cls == "quantitative":
        print(f"  min={f.findtext('min')}  max={f.findtext('max')}")
```

---

## Sorting

Sort elements appear at the worksheet level in `<sorts>`:

```xml
<sorts>
  <sort class='aggregate'
        column='[federated.abc].[none:Region:nk]'
        direction='descending'
        using='[federated.abc].[sum:Revenue:qk]' />
  <sort class='value'
        column='[federated.abc].[sum:Revenue:qk]'
        direction='ascending' />
</sorts>
```

| `class` | Sorts by |
|---|---|
| `value` | The field's own value |
| `aggregate` | An aggregate of another field (`using` attribute) |
| `alphabetic` | Alphabetical order |

---

## Panes and multi-pane layouts

Each `<pane>` represents one mark layer. Simple charts have one pane; dual-axis and layered charts have multiple.

### Single pane

```xml
<panes>
  <pane>
    <view><breakdown value='auto' /></view>
    <mark class='Bar' />
    <encodings>
      <color column='[federated.abc].[none:Region:nk]' />
    </encodings>
  </pane>
</panes>
```

### Dual-axis (multiple panes, shared x-axis)

Each pane gets an `id` and a `y-axis-name` linking it to a specific measure. `y-index` differentiates the secondary axis:

```xml
<panes>
  <!-- Primary axis: bar marks -->
  <pane id='0' y-axis-name='[federated.abc].[sum:Revenue:qk]'>
    <view><breakdown value='auto' /></view>
    <mark class='Bar' />
    <encodings>
      <color column='[federated.abc].[none:Category:nk]' />
    </encodings>
  </pane>

  <!-- Secondary axis: line marks, synchronized -->
  <pane id='1'
        y-axis-name='[federated.abc].[sum:Profit:qk]'
        y-index='1'>
    <view><breakdown value='auto' /></view>
    <mark class='Line' />
  </pane>
</panes>
```

### Layered (Area behind Line)

```xml
<panes>
  <pane id='0'>
    <mark class='Area' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-transparency' value='80' />
        <format attr='mark-color' value='#4e79a7' />
      </style-rule>
    </style>
  </pane>
  <pane id='1'>
    <mark class='Line' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-color' value='#4e79a7' />
        <format attr='line-interpolation' value='linear' />
      </style-rule>
    </style>
  </pane>
</panes>
```

---

## Style rules and formatting

`<style>` → `<style-rule element='...'>` → `<format attr='...' value='...' />` is the universal formatting system.

### Mark formatting

```xml
<style>
  <style-rule element='mark'>
    <format attr='mark-color' value='#4e79a7' />
    <format attr='mark-transparency' value='180' />        <!-- 0–255 -->
    <format attr='size' value='1.5' />
    <format attr='has-stroke' value='true' />
    <format attr='stroke-color' value='#29263d' />
    <format attr='line-interpolation' value='linear' />    <!-- line/area only -->
    <format attr='mark-labels-show' value='true' />
    <format attr='mark-labels-cull' value='true' />        <!-- hide overlapping labels -->
    <format attr='mark-labels-mode' value='all' />         <!-- 'all' | 'min-max' -->
    <format attr='mark-labels-range-scope' value='table' />
    <format attr='shape' value='Custom/windmill.png' />    <!-- custom shape image -->
  </style-rule>
</style>
```

### Axis formatting

```xml
<style>
  <style-rule element='axis'>
    <!-- Hide an axis title -->
    <format attr='title' scope='cols' value='' />
    <!-- Synchronize dual axes -->
    <encoding attr='space' field='[federated.abc].[sum:Revenue:qk]'
              field-type='quantitative' synchronized='true' type='space' />
    <!-- Hide an axis altogether -->
    <format attr='display' field='[federated.abc].[sum:Profit:qk]'
            scope='rows' value='false' />
  </style-rule>
</style>
```

### Label and header formatting

```xml
<style>
  <style-rule element='label'>
    <format attr='text-format' field='[federated.abc].[tmn:Order Date:ok]' value='*mmm' />
    <format attr='font-size' field='[federated.abc].[tmn:Order Date:ok]' value='7' />
  </style-rule>
</style>
```

### Gridlines and zero lines

```xml
<style>
  <style-rule element='gridline'>
    <format attr='stroke-size'       scope='rows' value='0' />
    <format attr='line-visibility'   scope='rows' value='off' />
  </style-rule>
  <style-rule element='zeroline'>
    <format attr='stroke-size'       scope='cols' value='0' />
    <format attr='line-visibility'   scope='cols' value='off' />
  </style-rule>
  <style-rule element='table-div'>
    <format attr='stroke-size'       scope='rows' value='0' />
    <format attr='line-visibility'   scope='rows' value='off' />
  </style-rule>
</style>
```

### Reading style rules with pytableau

```python
ws = wb.worksheets["Revenue by Region"]
for pane in ws.xml_node.findall(".//pane"):
    for rule in pane.findall("style/style-rule"):
        element = rule.get("element")
        for fmt in rule.findall("format"):
            print(f"  [{element}] {fmt.get('attr')} = {fmt.get('value')}")
```

### Mutating a mark color

```python
from lxml import etree

ws = wb.worksheets["Revenue by Region"]
pane = ws.xml_node.find(".//pane")

# Find or create style/style-rule[@element='mark']
style = pane.find("style")
if style is None:
    style = etree.SubElement(pane, "style")

rule = style.find("style-rule[@element='mark']")
if rule is None:
    rule = etree.SubElement(style, "style-rule")
    rule.set("element", "mark")

# Update or add mark-color format
color_fmt = rule.find("format[@attr='mark-color']")
if color_fmt is None:
    color_fmt = etree.SubElement(rule, "format")
    color_fmt.set("attr", "mark-color")
color_fmt.set("value", "#e15759")

wb.save_as("recolored.twbx")
```

---

## Customized tooltips and labels

### Tooltip with rich formatting

Tooltips support mixed bold/color/size runs and embedded field references in `<![CDATA[...]]>` blocks:

```xml
<customized-tooltip>
  <formatted-text>
    <run bold='true' fontcolor='#555555'>
      <![CDATA[<[federated.abc].[none:Order Date:ok]>]]>
    </run>
    <run>&#10;</run>   <!-- newline -->
    <run bold='true' fontcolor='#000000' fontsize='12'>
      <![CDATA[<[federated.abc].[sum:Revenue:qk]>]]>
    </run>
  </formatted-text>
</customized-tooltip>
```

Field references inside tooltips use the `<[datasource].[field]>` notation — Tableau substitutes the runtime value.

### Multi-line label

```xml
<customized-label>
  <formatted-text>
    <run fontcolor='#898989'>Capacity: </run>
    <run bold='true' fontcolor='#1e1d2f'>
      <![CDATA[<[federated.abc].[none:capacity_mw:qk]> MW]]>
    </run>
    <run>&#10;</run>
    <run fontcolor='#898989'>Owner: </run>
    <run bold='true' fontcolor='#1e1d2f'>
      <![CDATA[<[federated.abc].[none:owner:nk]>]]>
    </run>
  </formatted-text>
</customized-label>
```

### Worksheet title

```xml
<layout-options>
  <title>
    <formatted-text>
      <run>Revenue by Region</run>
    </formatted-text>
  </title>
</layout-options>
```

Read tooltip XML:
```python
ws = wb.worksheets["Revenue by Region"]
tooltip = ws.xml_node.find(".//customized-tooltip/formatted-text")
if tooltip is not None:
    for run in tooltip.findall("run"):
        print(run.text, run.get("fontcolor"), run.get("bold"))
```

---

## Axes

Axis elements live under `<pane>` and control range, title, and tick formatting.

```xml
<axis auto-range='false'
      column='[federated.abc].[sum:Revenue:qk]'
      title='Revenue ($)'
      type='quantitative'>
  <tick-marks>
    <tick-mark-spec gap='5000' type='major' />
    <tick-mark-spec type='minor' />
  </tick-marks>
  <range max='100000' min='0' />
</axis>
```

For dates, the axis column references an ordinal field:

```xml
<axis column='[federated.abc].[none:Order Date:ok]'
      type='ordinal' />
```

---

## Annotations

Annotations mark specific regions or points in a view.

**Area annotation** (highlights a rectangular region):
```xml
<annotations>
  <annotation class='area' id='0'>
    <formatted-text />
    <top-left>
      <visual-coordinate class='axis'>
        <x-coord cell-offset='0.01'><node-reference /></x-coord>
        <y-coord cell-offset='0.01'><node-reference /></y-coord>
      </visual-coordinate>
    </top-left>
    <bottom-right>
      <visual-coordinate class='axis'>
        <x-coord cell-offset='0.99'><node-reference /></x-coord>
        <y-coord cell-offset='0.99'><node-reference /></y-coord>
      </visual-coordinate>
    </bottom-right>
  </annotation>
</annotations>
```

**Point annotation** (pinned to a specific mark):
```xml
<annotation class='mark' id='1'>
  <formatted-text>
    <run bold='true'>Peak Sales</run>
  </formatted-text>
  <visual-coordinate class='axis'>
    <x-coord cell-offset='0.5'><node-reference /></x-coord>
    <y-coord cell-offset='0.75'><node-reference /></y-coord>
  </visual-coordinate>
</annotation>
```

---

## Dashboard zones

Dashboard layout is a tree of nested `<zone>` elements. Positions and sizes use integer coordinates (thousandths of total canvas size: 0–100000).

```xml
<zones>
  <!-- Root container (always full canvas) -->
  <zone h='100000' id='1' type-v2='layout-basic' w='100000' x='0' y='0'>

    <!-- Horizontal flow: splits left/right -->
    <zone h='100000' id='2' param='horz' type-v2='layout-flow' w='100000' x='0' y='0'>

      <!-- Left column: vertical stack -->
      <zone h='100000' id='3' param='vert' type-v2='layout-flow' w='70000' x='0' y='0'>

        <!-- Title bar -->
        <zone h='5000' id='4' type-v2='title' w='70000' x='0' y='0'>
          <zone-style>
            <format attr='background-color' value='#1a1a2e' />
            <format attr='border-style' value='none' />
            <format attr='margin' value='4' />
          </zone-style>
        </zone>

        <!-- Worksheet zone -->
        <zone h='47500' id='5' name='Revenue by Region' type-v2='worksheet'
              w='70000' x='0' y='5000' />

        <!-- Another worksheet -->
        <zone h='47500' id='6' name='Trend Over Time' type-v2='worksheet'
              w='70000' x='0' y='52500' />
      </zone>

      <!-- Right sidebar: fixed width -->
      <zone fixed-size='200' h='100000' id='7' is-fixed='true'
            param='vert' type-v2='layout-flow' w='30000' x='70000' y='0'>

        <!-- Legend/filter zone -->
        <zone h='30000' id='8' name='Region Filter'
              pane-specification-id='0'
              param='[federated.abc].[none:Region:nk]'
              type-v2='color' w='30000' x='70000' y='0' />
      </zone>

    </zone>
  </zone>
</zones>
```

### Zone type-v2 values

| `type-v2` | Description |
|---|---|
| `layout-basic` | Simple container (no flow direction) |
| `layout-flow` | Flow container: `param='horz'` (left→right) or `param='vert'` (top→bottom) |
| `worksheet` | A worksheet. `name` matches the worksheet name |
| `title` | Dashboard title bar |
| `text` | Free-text zone |
| `color` | Color legend / filter card |
| `filter` | Quick filter control |
| `blank` | Empty padding zone |

### Floating zones

Floating zones have an absolute position independent of the flow layout:

```xml
<zone fixed-size='160' h='15000' id='20' is-floating='true'
      w='20000' x='5000' y='80000'>
  <zone h='15000' id='21' name='KPI Card' type-v2='worksheet'
        w='20000' x='5000' y='80000' />
</zone>
```

### Zone styling

```xml
<zone-style>
  <format attr='background-color' value='#f5f5f5' />
  <format attr='border-color'     value='#cccccc' />
  <format attr='border-style'     value='solid' />
  <format attr='border-width'     value='1' />
  <format attr='margin'           value='8' />
  <format attr='padding'          value='4' />
</zone-style>
```

Read zone structure with pytableau:
```python
dash = wb.dashboards["Executive Summary"]
for zone in dash.xml_node.findall(".//zone"):
    ztype  = zone.get("type-v2")
    name   = zone.get("name", "")
    x, y   = zone.get("x", "?"), zone.get("y", "?")
    w, h   = zone.get("w", "?"), zone.get("h", "?")
    if ztype == "worksheet":
        print(f"  sheet={name!r:30s} pos=({x},{y}) size=({w}×{h})")
```

---

## Dashboard actions

Actions live inside `<actions>` directly under `<dashboard>`.

### Filter action

Filters one or more target sheets based on selection in the source:

```xml
<action caption='Filter by Region' name='[Action1_GUID]'>
  <activation auto-clear='true' type='on-select' />
  <source dashboard='Executive Summary' type='sheet' worksheet='Revenue by Region' />
  <command command='tsc:tsl-filter'>
    <param name='special-fields' value='all' />   <!-- or specific field list -->
    <param name='target' value='Trend Over Time' />
  </command>
</action>
```

### Highlight action

```xml
<action caption='Highlight Region' name='[Action2_GUID]'>
  <activation type='on-select' />
  <source dashboard='Executive Summary' type='sheet' worksheet='Revenue by Region' />
  <command command='tsc:tsl-highlight'>
    <param name='target' value='Top Products' />
  </command>
</action>
```

### URL action

```xml
<action caption='Open Details' name='[Action3_GUID]'>
  <activation type='on-select' />
  <source dashboard='Executive Summary' type='sheet' worksheet='Revenue by Region' />
  <command command='tsc:url-action'>
    <param name='url' value='https://internal.corp.com/details/<[Region]>' />
  </command>
</action>
```

### Parameter edit action

Sets a parameter value on click — used for button-driven filtering:

```xml
<edit-parameter-action caption='Last 30 Days' name='[Action4_GUID]'>
  <activation type='on-select' />
  <source dashboard='Executive Summary' type='sheet' worksheet='30D Button' />
  <agg-type type='attr' />
  <clear-option type='do-nothing' value='s:LROOT:' />
  <params>
    <param name='source-field' value='[federated.abc].[none:days_value:nk]' />
    <param name='target-parameter' value='[Parameters].[Days Range]' />
  </params>
</edit-parameter-action>
```

Read all filter actions with pytableau:
```python
dash = wb.dashboards["Executive Summary"]
for action in dash.xml_node.findall(".//action"):
    cmd = action.find("command")
    if cmd is not None and cmd.get("command") == "tsc:tsl-filter":
        source = action.find("source")
        print(f"  {action.get('caption')}: "
              f"{source.get('worksheet')} → "
              f"{cmd.find('param[@name=\"target\"]').get('value')}")
```

---

## Color palettes

Custom palettes are defined in `<preferences>`:

```xml
<preferences>
  <!-- Sequential palette (gradient) -->
  <color-palette custom='true' name='Corporate Reds' type='ordered-sequential'>
    <color>#fff5f0</color>
    <color>#fee0d2</color>
    <color>#fc9272</color>
    <color>#fb6a4a</color>
    <color>#de2d26</color>
    <color>#a50f15</color>
  </color-palette>

  <!-- Diverging palette -->
  <color-palette custom='true' name='Diverging' type='ordered-diverging'>
    <color>#2166ac</color>
    <color>#67a9cf</color>
    <color>#f7f7f7</color>
    <color>#ef8a62</color>
    <color>#b2182b</color>
  </color-palette>

  <!-- Categorical palette -->
  <color-palette name='Corporate' type='regular'>
    <color>#1f77b4</color>
    <color>#ff7f0e</color>
    <color>#2ca02c</color>
    <color>#d62728</color>
    <color>#9467bd</color>
  </color-palette>
</preferences>
```

| `type` | Use case |
|---|---|
| `regular` | Categorical (distinct colors per dimension member) |
| `ordered-sequential` | Low-to-high gradient (heatmaps, density) |
| `ordered-diverging` | Diverging scale (negative/positive, deviation) |

Read and modify palette with pytableau:
```python
from lxml import etree

prefs = wb.xml_root.find("preferences")
if prefs is None:
    prefs = etree.SubElement(wb.xml_root, "preferences")

# Add a custom categorical palette
palette = etree.SubElement(prefs, "color-palette")
palette.set("name", "My Brand")
palette.set("type", "regular")
for hex_color in ["#003f5c", "#58508d", "#bc5090", "#ff6361", "#ffa600"]:
    color = etree.SubElement(palette, "color")
    color.text = hex_color

wb.save_as("branded.twbx")
```

---

## Composition rules

These rules govern how the pieces documented above fit together. Tableau XML is **not** free-form: each element has required parents, siblings that must appear in a fixed order, and encoding combinations that are only valid for specific mark types. Violating these rules produces a workbook that Tableau will either silently ignore or refuse to render.

---

### Rule 1 — Worksheet nesting order is strict

Every worksheet follows this exact nesting path with no exceptions:

```
<worksheet>
  └── <table>
        ├── <view>             ← shelves, filters, sorts live here
        │     ├── <datasource-dependencies>
        │     ├── <filter>...  ← filters BEFORE sorts
        │     ├── <sort>...    ← sorts AFTER filters
        │     ├── <rows>
        │     └── <cols>
        ├── <style>            ← worksheet-level style rules (optional)
        └── <panes>
              └── <pane>...   ← at least one pane always required
```

Placing a `<filter>` outside `<view>`, or swapping `<rows>` above `<panes>`, produces a workbook Tableau cannot parse correctly. When building XML from scratch, always follow this order.

---

### Rule 2 — Every worksheet needs at least one pane; the primary pane has no `id`

```xml
<!-- Minimal valid worksheet — primary pane, no id -->
<panes>
  <pane>
    <view><breakdown value='auto' /></view>
    <mark class='Automatic' />
  </pane>
</panes>
```

Secondary panes are numbered starting at `1`. Pane order in the XML determines rendering order (later panes draw on top):

```xml
<panes>
  <pane>               <!-- primary: id omitted → rendered first -->
    <mark class='Area' />
  </pane>
  <pane id='1'>        <!-- secondary: drawn on top of primary -->
    <mark class='Line' />
  </pane>
</panes>
```

---

### Rule 3 — Mark type determines which encodings and shelves are valid

Not all encodings are valid with all mark types. The constraints observed across the sample workbooks:

| Mark | Rows/Cols | `<color>` | `<size>` | `<text>` | `<wedge-size>` | `<geometry>` | `<shape>` |
|---|---|---|---|---|---|---|---|
| `Bar` | At least one non-empty | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `Line` | At least one non-empty | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `Area` | At least one non-empty | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `Circle` | Both non-empty (scatter) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `Pie` | Rows empty, Cols has measure | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ |
| `Text` | Either or both empty | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `Shape` | Either or both | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| `GanttBar` | Both non-empty | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `Multipolygon` | Lat (rows) + Lon (cols) | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ |
| `Automatic` | Any | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |

**Hard constraints:**
- `<wedge-size>` is only valid inside a Pie pane. Tableau ignores it on any other mark type.
- `<geometry>` is only valid with `Multipolygon`. It requires `Latitude (generated)` on Rows and `Longitude (generated)` on Cols.
- `<shape>` encoding is only meaningful with `Shape` marks; on other marks the shape attribute in `<style-rule>` is used instead.
- Pie charts use an empty `<rows />` and put the measure on `<cols>`. The color encoding determines the pie segments.

---

### Rule 4 — Dual-axis panes are linked by `y-axis-name`, not by position

For a dual-axis chart, both the Rows shelf and the secondary panes must agree on the field name:

```xml
<!-- Rows: two measures -->
<rows>([federated.abc].[sum:Revenue:qk] + [federated.abc].[sum:Profit:qk])</rows>

<panes>
  <!-- Primary pane — no y-axis-name; implicitly owns first measure -->
  <pane>
    <mark class='Bar' />
    <encodings><color column='[federated.abc].[none:Region:nk]' /></encodings>
  </pane>

  <!-- Secondary pane — y-axis-name MUST exactly match the second rows measure -->
  <pane id='1'
        y-axis-name='[federated.abc].[sum:Profit:qk]'
        y-index='1'>
    <mark class='Line' />
  </pane>
</panes>
```

If `y-axis-name` doesn't exactly match the field reference string on the Rows shelf, Tableau silently falls back to the primary axis — both panes end up on the same axis.

---

### Rule 5 — Encoding color vs. style-rule color: encoding wins

When both are present, the `<encodings><color>` field-based mapping takes precedence over the static `<style-rule element='mark'><format attr='mark-color'>` value:

```xml
<pane>
  <mark class='Bar' />
  <encodings>
    <!-- This wins — bars are colored by Region -->
    <color column='[federated.abc].[none:Region:nk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <!-- This is ignored when a color encoding is present -->
      <format attr='mark-color' value='#4e79a7' />
    </style-rule>
  </style>
</pane>
```

Use `mark-color` in `<style-rule>` only when there is **no** `<color>` encoding. Use the encoding when color should vary by data.

---

### Rule 6 — Pane-level styles override worksheet-level styles

Style rules can appear at two levels:

```xml
<table>
  <view>...</view>

  <!-- Worksheet-level: applies to all panes -->
  <style>
    <style-rule element='gridline'>
      <format attr='line-visibility' scope='rows' value='off' />
    </style-rule>
  </style>

  <panes>
    <pane>
      <mark class='Bar' />
      <!-- Pane-level: overrides the worksheet-level rule for this pane only -->
      <style>
        <style-rule element='mark'>
          <format attr='mark-color' value='#e15759' />
        </style-rule>
      </style>
    </pane>
  </panes>
</table>
```

The full precedence chain (highest to lowest):

1. Pane-level `<style>` inside `<pane>`
2. Worksheet-level `<style>` inside `<table>` (but outside `<panes>`)
3. Workbook-level `<preferences>` (fonts, color palettes)

---

### Rule 7 — Filters live inside `<view>` and apply to all panes

Filters are scoped to the entire worksheet, not to individual panes. A filter placed inside `<view>` restricts what data all panes see:

```xml
<view>
  <!-- Filters come before sorts and before rows/cols -->
  <filter class='quantitative' column='...' included-values='in-range'>
    <min>#2024-01-01#</min>
    <max>#2024-12-31#</max>
  </filter>
  <sort class='aggregate' ... />
  <rows>...</rows>
  <cols>...</cols>
</view>
```

Filters **can** reference fields that are not on any shelf — this is how "hidden" dimension filters work. The `context='true'` flag can appear on any filter type (not just dates) to make it a context filter that processes before LOD expressions.

---

### Rule 8 — Dashboard zone tree has a strict root and valid parent/child types

The zone tree must always start with a single `layout-basic` root zone that spans the full canvas (`x=0, y=0, w=100000, h=100000`). Valid parent/child relationships:

| Parent type | Valid child types |
|---|---|
| `layout-basic` | `layout-flow`, `layout-basic`, any leaf type |
| `layout-flow` | `layout-flow`, `layout-basic`, any leaf type |
| Any leaf type | ❌ Leaf zones cannot have children |

**Leaf zone types** (no children allowed): `worksheet`, `title`, `text`, `color`, `filter`, `blank`

**`layout-flow` param is required**: A `layout-flow` zone with no `param` attribute will be treated as vertical. Always set `param='horz'` or `param='vert'` explicitly.

**Zone IDs must be unique** across the entire dashboard. Tableau uses IDs to track zone identity during interaction (selection, filtering). Duplicate IDs cause unpredictable behavior.

---

### Rule 9 — Dashboard actions must reference existing sheet and dashboard names

Actions are not validated at parse time, but a filter or highlight action that references a non-existent source worksheet or target dashboard simply does nothing. The `name` attribute on `<action>` must be globally unique (Tableau generates GUIDs like `[Action1_6D1C83659B...`).

The `<source>` element's `worksheet` attribute must exactly match a worksheet name that is actually placed in the dashboard as a zone:

```xml
<!-- This action will silently fail if "Old Sheet Name" is not a zone in the dashboard -->
<source dashboard='Executive Summary' type='sheet' worksheet='Old Sheet Name' />
```

When renaming worksheets or reorganizing dashboards programmatically, always update action source/target references to match.

---

### Rule 10 — `<customized-tooltip>` and `<customized-label>` live inside `<pane>`, not `<encodings>`

Tooltips and labels are pane-level, not encoding-level:

```xml
<pane>
  <mark class='Bar' />
  <encodings>
    <color column='...' />
    <tooltip column='...' />   <!-- field reference for automatic tooltip -->
  </encodings>
  <!-- Customized tooltip: replaces automatic; lives alongside encodings, not inside them -->
  <customized-tooltip>
    <formatted-text>
      <run bold='true'><![CDATA[<[field_ref]>]]></run>
    </formatted-text>
  </customized-tooltip>
</pane>
```

`<tooltip>` inside `<encodings>` adds a field to the automatic tooltip. `<customized-tooltip>` replaces the automatic tooltip entirely. Both can coexist in the same pane — the customized-tooltip takes effect if it has content.

---

### Putting it all together — a minimal bar chart from scratch

```xml
<worksheet name='Revenue by Region'>
  <table>
    <view>
      <!-- 1. datasource dependency -->
      <datasource-dependencies datasource='federated.abc'>
        <column caption='Region'  datatype='string'  name='[Region]'  role='dimension' type='nominal' />
        <column caption='Revenue' datatype='real'    name='[Revenue]' role='measure'   type='quantitative' />
      </datasource-dependencies>

      <!-- 2. filter (before rows/cols) -->
      <filter class='categorical' column='[federated.abc].[none:Region:nk]'>
        <groupfilter function='member' level='[none:Region:nk]' member='North' />
      </filter>

      <!-- 3. sort (after filters) -->
      <sort class='aggregate'
            column='[federated.abc].[none:Region:nk]'
            direction='descending'
            using='[federated.abc].[sum:Revenue:qk]' />

      <!-- 4. shelves -->
      <rows>[federated.abc].[none:Region:nk]</rows>
      <cols>[federated.abc].[sum:Revenue:qk]</cols>
    </view>

    <!-- 5. worksheet-level style (optional) -->
    <style>
      <style-rule element='gridline'>
        <format attr='line-visibility' scope='rows' value='off' />
      </style-rule>
    </style>

    <!-- 6. panes (required) -->
    <panes>
      <pane>
        <view><breakdown value='auto' /></view>
        <mark class='Bar' />
        <encodings>
          <color column='[federated.abc].[none:Region:nk]' />
          <tooltip column='[federated.abc].[sum:Revenue:qk]' />
        </encodings>
        <style>
          <style-rule element='mark'>
            <format attr='mark-labels-show' value='true' />
          </style-rule>
        </style>
        <customized-tooltip>
          <formatted-text>
            <run fontcolor='#555555'>Region: </run>
            <run bold='true'><![CDATA[<[federated.abc].[none:Region:nk]>]]></run>
            <run>&#10;</run>
            <run fontcolor='#555555'>Revenue: </run>
            <run bold='true'><![CDATA[<[federated.abc].[sum:Revenue:qk]>]]></run>
          </formatted-text>
        </customized-tooltip>
      </pane>
    </panes>
  </table>
</worksheet>
```

---

### Quick decision guide

```
What do I want to change?
│
├── Mark type (bar, line, pie…)
│     └── Set <mark class='…'> inside the pane
│         Check Rule 3 — some marks require specific shelf/encoding combos
│
├── Which field drives color/size/label
│     └── Add/update <encodings><color column='…' /> etc. inside the pane
│         Remember Rule 5 — encoding beats style-rule for color
│
├── Filter the data shown
│     └── Add <filter> inside <view> (Rule 7)
│         Can reference fields not on shelves
│
├── Static formatting (colors, fonts, gridlines)
│     └── Add <style><style-rule element='…'>
│         Inside <pane> for pane-only effect (Rule 6)
│         Inside <table> for worksheet-wide effect
│
├── Custom tooltip or label text
│     └── Add <customized-tooltip> or <customized-label> inside <pane> (Rule 10)
│
├── Dual-axis chart
│     └── Put both measures on <rows>, add second <pane id='1'>
│         with y-axis-name matching the second measure (Rule 4)
│
└── Dashboard layout
      └── Zone tree: root layout-basic → layout-flow → leaf zones (Rule 8)
          All zone IDs must be unique
          Action source/target names must match actual worksheet names (Rule 9)
```

---

### Inspect worksheet visualization type

```python
from pytableau import Workbook

wb = Workbook.open("report.twbx")
ws = wb.worksheets["Revenue by Region"]

mark = ws.xml_node.find(".//pane/mark")
print(mark.get("class") if mark is not None else "unknown")   # → "Bar"
```

### List all encodings across worksheets

```python
for ws in wb.worksheets:
    for enc in ws.xml_node.findall(".//encodings/*"):
        print(f"{ws.name}: {enc.tag} = {enc.get('column')}")
```

### Change a mark type

```python
ws = wb.worksheets["Revenue by Region"]
for mark in ws.xml_node.findall(".//mark"):
    mark.set("class", "Line")
wb.save_as("line_version.twbx")
```

### List all filters in a worksheet

```python
ws = wb.worksheets["Revenue by Region"]
for f in ws.xml_node.findall(".//filter"):
    cls = f.get("class")
    col = f.get("column")
    print(f"  [{cls}] {col}")
    if cls == "quantitative":
        print(f"    range: {f.findtext('min')} – {f.findtext('max')}")
```

### Add a range filter

```python
from lxml import etree

ws = wb.worksheets["Revenue by Region"]
view = ws.xml_node.find(".//view")

f = etree.SubElement(view, "filter")
f.set("class", "quantitative")
f.set("column", "[federated.abc].[none:Order Date:qk]")
f.set("included-values", "in-range")
etree.SubElement(f, "min").text = "#2024-01-01#"
etree.SubElement(f, "max").text = "#2024-12-31#"

wb.save_as("filtered.twbx")
```

### Hide gridlines on all worksheets

```python
from lxml import etree

for ws in wb.worksheets:
    for pane in ws.xml_node.findall(".//pane"):
        style = pane.find("style")
        if style is None:
            style = etree.SubElement(pane, "style")
        rule = style.find("style-rule[@element='gridline']")
        if rule is None:
            rule = etree.SubElement(style, "style-rule")
            rule.set("element", "gridline")
        for scope in ("rows", "cols"):
            vis = etree.SubElement(rule, "format")
            vis.set("attr", "line-visibility")
            vis.set("scope", scope)
            vis.set("value", "off")

wb.save_as("no_gridlines.twbx")
```

### Resize a dashboard zone

```python
dash = wb.dashboards["Executive Summary"]
for zone in dash.xml_node.findall(".//zone[@name='Revenue by Region']"):
    zone.set("h", "60000")   # increase height to 60% of canvas

wb.save_as("resized.twbx")
```
