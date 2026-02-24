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
15. [Chart type reference](#chart-type-reference)
16. [Composition rules — how the pieces fit together](#composition-rules)
17. [Reading and mutating with pytableau](#reading-and-mutating-with-pytableau)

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

## Chart type reference

Every chart type in Tableau is a combination of a mark class, shelf configuration, and encodings — there is no separate "chart type" attribute in the XML. The table below maps each chart type to its XML recipe, followed by detailed entries for each group.

### Quick-reference table

| Chart Type | Mark class | Rows | Cols | Key encodings | Panes |
|---|---|---|---|---|---|
| Text Table (Crosstab) | `Text` | Dimensions | Dimensions | `<text>` measure | 1 |
| Highlight Table | `Square` | Dimensions | Dimensions | `<color>` measure | 1 |
| Heat Map | `Square` | Dimension | Dimension | `<color>` + `<size>` measure | 1 |
| Horizontal Bar Chart | `Bar` | Dimension | Measure | optional `<color>` | 1 |
| Stacked Bar Chart | `Bar` | Measure | Dimension | `<color>` dimension (stacks) | 1 |
| Side-by-Side Bar Chart | `Bar` | Dimension | Dimension + Measure | `<color>` dimension | 1 |
| Line Chart (Continuous) | `Line` | Measure | Continuous date | optional `<color>` | 1 |
| Line Chart (Discrete) | `Line` | Measure | Discrete date | optional `<color>` | 1 |
| Dual-Line (Non-Synchronized) | `Line` | 2 Measures | Date | — | 2 (unsynchronized) |
| Area Chart (Continuous) | `Area` | Measure | Continuous date | optional `<color>` | 1 |
| Area Chart (Discrete) | `Area` | Measure | Discrete date | optional `<color>` | 1 |
| Symbol Map | `Circle` / `Shape` | Lat | Lon | `<size>`, `<color>` | 1 |
| Filled Map (Choropleth) | `Multipolygon` | Lat | Lon | `<geometry>`, `<color>` | 1 |
| Scatter Plot | `Circle` | Measure | Measure | `<color>`, `<size>` | 1 |
| Histogram | `Bar` | Count/Measure | Binned dimension | — | 1 |
| Box-and-Whisker Plot | `Circle` | Measure (disagg.) | Dimension | — | 1 |
| Circle View | `Circle` | Measure | Dimension | optional `<color>` | 1 |
| Side-by-Side Circle View | `Circle` | Measure | Dimension + Dimension | `<color>` | 1 |
| Pie Chart | `Pie` | *(empty)* | Measure | `<color>` dim, `<wedge-size>` measure | 1 |
| Treemap | `Square` | *(empty)* | *(empty)* | `<size>` + `<color>` measure | 1 |
| Packed Bubbles | `Circle` | *(empty)* | *(empty)* | `<size>` measure, `<color>` dim | 1 |
| Gantt Chart | `GanttBar` | Dimension | Date (start) | `<size>` = duration | 1 |
| Bullet Graph | `Bar` + `Circle` | Measure | Dimension | reference lines | 2 |
| Dual Combination Chart | `Bar` + `Line` | 2 Measures | Date/Dim | `<color>` | 2 |
| Donut Chart | `Pie` (×2) | *(empty)* | 2 Measures | `<color>`, `<wedge-size>` | 2 |
| Waterfall Chart | `GanttBar` | Measure | Dimension | calculated base field | 1 |
| Pareto Chart | `Bar` + `Line` | 2 Measures | Dimension | cumulative % calc | 2 |
| Lollipop Chart | `GanttBar` + `Circle` | 2 Measures | Dimension | — | 2 |
| Word Cloud | `Text` | *(empty)* | *(empty)* | `<size>` measure, `<text>` dim | 1 |
| Radar / Spider Chart | `Line` + path calc | Measure | Computed angle | path LOD | 1+ |
| Sankey Diagram | `Line` + path calc | *(path field)* | *(path field)* | Bezier calc fields | 1 |
| Motion Chart | any + Pages shelf | Measure | Dimension | `<pages>` date/dim | 1 |

---

### Tables

#### Text Table (Crosstab)

Dimensions on both shelves; a `<text>` encoding for the measure being displayed.

```xml
<rows>[ds].[none:Category:nk]</rows>
<cols>[ds].[yr:Order Date:ok]</cols>

<pane>
  <mark class='Text' />
  <encodings>
    <text    column='[ds].[sum:Revenue:qk]' />
    <tooltip column='[ds].[sum:Revenue:qk]' />
  </encodings>
</pane>
```

#### Highlight Table

Same shelf structure as a text table. Uses `Square` marks with `<color>` so cell background shows a gradient, and optionally `<text>` to also print the value.

```xml
<rows>[ds].[none:Sub-Category:nk]</rows>
<cols>[ds].[yr:Order Date:ok]</cols>

<pane>
  <mark class='Square' />
  <encodings>
    <color  column='[ds].[sum:Revenue:qk]' />
    <text   column='[ds].[sum:Revenue:qk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='size' value='1.0' />
    </style-rule>
  </style>
</pane>
```

#### Heat Map

Like a highlight table but `<size>` encodes a second measure so cells have variable area. Commonly used with two dimensions.

```xml
<rows>[ds].[none:Region:nk]</rows>
<cols>[ds].[none:Category:nk]</cols>

<pane>
  <mark class='Square' />
  <encodings>
    <color column='[ds].[sum:Profit:qk]' />
    <size  column='[ds].[sum:Revenue:qk]' />
    <text  column='[ds].[sum:Revenue:qk]' />
  </encodings>
</pane>
```

---

### Bar charts

#### Horizontal Bar Chart

Dimension on Rows, measure on Cols produces horizontal bars. Swapping them produces vertical bars.

```xml
<rows>[ds].[none:Region:nk]</rows>
<cols>[ds].[sum:Revenue:qk]</cols>

<pane>
  <mark class='Bar' />
  <encodings>
    <color   column='[ds].[none:Region:nk]' />
    <tooltip column='[ds].[sum:Revenue:qk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='size' value='0.65' />
    </style-rule>
  </style>
</pane>
```

#### Stacked Bar Chart

The `<color>` encoding determines the stacking dimension. Tableau automatically stacks bars when a dimension is placed on color.

```xml
<rows>[ds].[sum:Revenue:qk]</rows>
<cols>[ds].[none:Order Date:ok]</cols>

<pane>
  <mark class='Bar' />
  <encodings>
    <!-- Color encoding = stacking key -->
    <color column='[ds].[none:Segment:nk]' />
  </encodings>
</pane>
```

#### Side-by-Side Bar Chart

Two dimensions on the same shelf (one as the outer header, one as the inner grouping) with a measure on the opposite shelf.

```xml
<rows>[ds].[sum:Revenue:qk]</rows>
<!-- Two dimensions on Cols creates side-by-side groups -->
<cols>([ds].[none:Region:nk] + [ds].[none:Category:nk])</cols>

<pane>
  <mark class='Bar' />
  <encodings>
    <color column='[ds].[none:Category:nk]' />
  </encodings>
</pane>
```

---

### Line and area charts

#### Line Chart (Continuous)

A continuous (green-pill) date on one axis produces a connected line with a true time axis. The field reference uses truncation aggregations like `tdy:` (day), `tmn:` (month), `tyr:` (year).

```xml
<rows>[ds].[sum:Revenue:qk]</rows>
<cols>[ds].[tdy:Order Date:ok]</cols>   <!-- continuous day truncation -->

<pane>
  <mark class='Line' />
  <style>
    <style-rule element='mark'>
      <format attr='line-interpolation' value='linear' />
      <format attr='mark-color' value='#4e79a7' />
    </style-rule>
  </style>
</pane>
```

#### Line Chart (Discrete)

A discrete (blue-pill) date creates headers rather than a continuous axis. The field reference uses exact date-part functions like `yr:`, `my:` (month-year), or `none:` for a specific date value.

```xml
<rows>[ds].[sum:Revenue:qk]</rows>
<cols>[ds].[yr:Order Date:ok]</cols>    <!-- discrete year → column headers -->

<pane>
  <mark class='Line' />
</pane>
```

**Key difference in XML:** continuous dates use truncation aggregations (`tdy`, `tmn`, `tyr`); discrete dates use date-part functions (`yr`, `my`, `qr`). Tableau renders them fundamentally differently — continuous produces an axis, discrete produces headers.

#### Dual-Line Chart (Non-Synchronized)

Two Line panes with different y-axes. Critically, the axes are **not** synchronized — each has its own independent range. To prevent Tableau from synchronizing them, omit the `synchronized='true'` attribute on the axis encoding.

```xml
<rows>([ds].[sum:Revenue:qk] + [ds].[sum:Units Sold:qk])</rows>
<cols>[ds].[tdy:Order Date:ok]</cols>

<panes>
  <!-- Primary pane — implicitly owns first rows measure -->
  <pane>
    <mark class='Line' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-color' value='#4e79a7' />
      </style-rule>
    </style>
  </pane>

  <!-- Secondary pane — independent axis (no synchronized attribute) -->
  <pane id='1' y-axis-name='[ds].[sum:Units Sold:qk]' y-index='1'>
    <mark class='Line' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-color' value='#f28e2b' />
      </style-rule>
    </style>
  </pane>
</panes>
```

Compare with a **synchronized** dual axis (e.g., Dual Combination Chart below), which adds `synchronized='true'` to the axis style-rule.

#### Area Chart (Continuous / Discrete)

Identical shelf logic to line charts; only the mark class changes. Stacked areas use a `<color>` encoding.

```xml
<rows>[ds].[sum:Revenue:qk]</rows>
<cols>[ds].[tdy:Order Date:ok]</cols>

<pane>
  <mark class='Area' />
  <encodings>
    <!-- Color encoding stacks the areas by segment -->
    <color column='[ds].[none:Segment:nk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='mark-transparency' value='180' />
      <format attr='line-interpolation' value='linear' />
    </style-rule>
  </style>
</pane>
```

For a discrete area chart, change the Cols field to `[ds].[yr:Order Date:ok]` (blue pill date).

---

### Maps

#### Symbol Map

Latitude on Rows, Longitude on Cols (both auto-generated by Tableau). Mark class is `Circle` or `Shape`. Size and color encode data values.

```xml
<rows>[ds].[Latitude (generated)]</rows>
<cols>[ds].[Longitude (generated)]</cols>

<pane>
  <mark class='Circle' />
  <encodings>
    <color  column='[ds].[none:Region:nk]' />
    <size   column='[ds].[sum:Revenue:qk]' />
    <detail column='[ds].[none:City:nk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='mark-transparency' value='180' />
    </style-rule>
  </style>
</pane>
```

#### Filled Map (Choropleth)

Uses `Multipolygon` marks with a `<geometry>` encoding pointing to the auto-generated geometry column. The `<color>` encoding fills each polygon.

```xml
<rows>[ds].[Latitude (generated)]</rows>
<cols>[ds].[Longitude (generated)]</cols>

<pane>
  <mark class='Multipolygon' />
  <mark-sizing mark-sizing-setting='marks-scaling-off' />
  <encodings>
    <geometry column='[ds].[Geometry (generated)]' />
    <color    column='[ds].[sum:Revenue:qk]' />
    <text     column='[ds].[none:State:nk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='has-stroke'   value='true' />
      <format attr='stroke-color' value='#ffffff' />
    </style-rule>
  </style>
</pane>
```

---

### Scatter, circle, and distribution charts

#### Scatter Plot

Two measures — one on Rows, one on Cols. `Circle` or `Shape` marks. Color and size encode additional dimensions.

```xml
<rows>[ds].[sum:Profit:qk]</rows>
<cols>[ds].[sum:Revenue:qk]</cols>

<pane>
  <mark class='Circle' />
  <encodings>
    <color  column='[ds].[none:Category:nk]' />
    <size   column='[ds].[cnt:Orders:qk]' />
    <detail column='[ds].[none:Sub-Category:nk]' />
  </encodings>
</pane>
```

#### Histogram

A binned dimension (created with `BIN()` in a calculated field) on one shelf; a count measure on the other. Looks like a bar chart but the Cols field is an ordinal bin, not a free dimension.

```xml
<!-- Calculated field: [Profit Bin] = INT([Profit] / 100) * 100 -->

<rows>[ds].[cnt:Orders:qk]</rows>
<cols>[ds].[none:Profit Bin:ok]</cols>   <!-- ordinal bin field -->

<pane>
  <mark class='Bar' />
  <style>
    <style-rule element='mark'>
      <format attr='size' value='1.0' />   <!-- fill gaps between bars -->
    </style-rule>
  </style>
</pane>
```

#### Box-and-Whisker Plot

Uses `Circle` marks with **aggregation turned off** (individual marks per row). The box/whisker rendering is a Tableau-computed overlay — it is not stored as separate XML elements. The key setting is disaggregating the measure so each row is a separate mark.

```xml
<rows>[ds].[none:Profit:qk]</rows>    <!-- note: none: not sum: — disaggregated -->
<cols>[ds].[none:Category:nk]</cols>

<pane>
  <mark class='Circle' />
  <style>
    <style-rule element='mark'>
      <format attr='size' value='0.3' />
      <format attr='mark-transparency' value='150' />
    </style-rule>
  </style>
</pane>
```

To enable box-plot rendering, Tableau adds a `<reference-line>` for the box bounds — but visually the boxes/whiskers appear as computed decoration on top of the disaggregated Circle marks.

#### Circle View

A dimension on one shelf, a measure on the other, with `Circle` marks. Unlike a bar chart, there is no bar length — each circle sits at its value position.

```xml
<rows>[ds].[sum:Revenue:qk]</rows>
<cols>[ds].[none:Category:nk]</cols>

<pane>
  <mark class='Circle' />
  <encodings>
    <color column='[ds].[none:Category:nk]' />
  </encodings>
</pane>
```

#### Side-by-Side Circle View

Two dimensions on one shelf creates side-by-side groupings. The same as a side-by-side bar chart but with `Circle` marks.

```xml
<rows>[ds].[sum:Revenue:qk]</rows>
<cols>([ds].[none:Region:nk] + [ds].[none:Category:nk])</cols>

<pane>
  <mark class='Circle' />
  <encodings>
    <color column='[ds].[none:Category:nk]' />
  </encodings>
</pane>
```

---

### Pie and donut

#### Pie Chart

`Pie` mark with empty Rows. The measure goes on Cols (which controls the total size of each pie when there are multiple). `<wedge-size>` encodes the measure that determines slice angle; `<color>` determines the segment dimension.

```xml
<rows />
<cols>[ds].[sum:Revenue:qk]</cols>   <!-- omit for a single pie; add measure for small multiples -->

<pane>
  <mark class='Pie' />
  <mark-sizing mark-sizing-setting='marks-scaling-off' />
  <encodings>
    <color      column='[ds].[none:Category:nk]' />
    <wedge-size column='[ds].[sum:Revenue:qk]' />
    <text       column='[ds].[attr:Category:nk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='size'              value='1.5' />
      <format attr='mark-labels-show'  value='true' />
    </style-rule>
  </style>
</pane>
```

#### Donut Chart

A donut is two Pie panes on a dual axis: the outer pane renders the colored segments; the inner pane renders a single white (or background-colored) filled circle to create the hole. The inner pane uses a constant calculated field for its `<wedge-size>` to make one full-circle slice.

```xml
<!-- Calculated field: [Donut Center] = MIN(1) — always returns 1, single white slice -->

<rows />
<cols>([ds].[sum:Revenue:qk] + [ds].[none:Donut Center:qk])</cols>

<panes>
  <!-- Outer ring: colored segments -->
  <pane>
    <mark class='Pie' />
    <mark-sizing mark-sizing-setting='marks-scaling-off' />
    <encodings>
      <color      column='[ds].[none:Category:nk]' />
      <wedge-size column='[ds].[sum:Revenue:qk]' />
      <text       column='[ds].[attr:Category:nk]' />
    </encodings>
    <style>
      <style-rule element='mark'>
        <format attr='size' value='1.8' />
      </style-rule>
    </style>
  </pane>

  <!-- Inner circle: solid white to create the hole -->
  <pane id='1' x-axis-name='[ds].[none:Donut Center:qk]' x-index='1'>
    <mark class='Pie' />
    <mark-sizing mark-sizing-setting='marks-scaling-off' />
    <encodings>
      <wedge-size column='[ds].[none:Donut Center:qk]' />
    </encodings>
    <style>
      <style-rule element='mark'>
        <format attr='size'       value='0.9' />
        <format attr='mark-color' value='#ffffff' />   <!-- matches background color -->
      </style-rule>
    </style>
  </pane>
</panes>
```

---

### Spatial / layout marks

#### Treemap

Both shelves are empty. `Square` marks tile automatically based on `<size>`. `<color>` adds a second data dimension.

```xml
<rows />
<cols />

<pane>
  <mark class='Square' />
  <encodings>
    <size   column='[ds].[sum:Revenue:qk]' />
    <color  column='[ds].[sum:Profit:qk]' />
    <text   column='[ds].[none:Sub-Category:nk]' />
    <detail column='[ds].[none:Category:nk]' />
  </encodings>
</pane>
```

#### Packed Bubbles

Like a treemap but with `Circle` marks. Both shelves empty; `<size>` determines bubble area; `<color>` and `<detail>` segment the bubbles.

```xml
<rows />
<cols />

<pane>
  <mark class='Circle' />
  <encodings>
    <size   column='[ds].[sum:Revenue:qk]' />
    <color  column='[ds].[none:Category:nk]' />
    <label  column='[ds].[none:Sub-Category:nk]' />
    <detail column='[ds].[none:Sub-Category:nk]' />
  </encodings>
</pane>
```

#### Word Cloud

`Text` marks with empty shelves. `<size>` encodes a frequency/measure (makes high-value words larger); `<text>` encodes the word dimension; `<color>` optional.

```xml
<rows />
<cols />

<pane>
  <mark class='Text' />
  <encodings>
    <text  column='[ds].[none:Keyword:nk]' />
    <size  column='[ds].[cnt:Mentions:qk]' />
    <color column='[ds].[none:Category:nk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='mark-labels-show' value='true' />
    </style-rule>
  </style>
</pane>
```

---

### Timeline charts

#### Gantt Chart

`GanttBar` marks with a date (start) on Cols, the resource/item on Rows. The `<size>` encoding controls bar length (duration). This is typically a calculated field: `DATEDIFF('day', [Start Date], [End Date])`.

```xml
<rows>[ds].[none:Task:nk]</rows>
<cols>[ds].[none:Start Date:ok]</cols>

<pane>
  <mark class='GanttBar' />
  <encodings>
    <size  column='[ds].[none:Duration Days:qk]' />  <!-- calc: DATEDIFF -->
    <color column='[ds].[none:Status:nk]' />
  </encodings>
</pane>
```

#### Waterfall Chart

Uses `GanttBar` marks where bars originate from a **running sum base** rather than zero. Requires two calculated fields: one for the running total (the bar's starting position) and one for the individual segment value (the bar's length).

```xml
<!-- Calc 1: [Running Total] = RUNNING_SUM(SUM([Value])) - SUM([Value])
     Calc 2: [Bar Size]      = SUM([Value])  (positive = upward, negative = downward) -->

<rows>([ds].[usr:Running Total:qk] + [ds].[usr:Bar Size:qk])</rows>
<cols>[ds].[none:Step:nk]</cols>

<panes>
  <!-- Primary pane: transparent base bars (invisible foundation) -->
  <pane>
    <mark class='GanttBar' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-transparency' value='0' />   <!-- invisible -->
      </style-rule>
    </style>
  </pane>

  <!-- Secondary pane: colored segment bars -->
  <pane id='1' y-axis-name='[ds].[usr:Bar Size:qk]' y-index='1'>
    <mark class='GanttBar' />
    <encodings>
      <color column='[ds].[none:IsPositive:nk]' />   <!-- calc: SUM([Value]) >= 0 -->
    </encodings>
  </pane>
</panes>
```

---

### Multi-pane / dual-axis charts

#### Dual Combination Chart (Bar + Line)

Two measures on Rows, two panes with different mark types. Optionally synchronized.

```xml
<rows>([ds].[sum:Revenue:qk] + [ds].[sum:Profit Margin:qk])</rows>
<cols>[ds].[tdy:Order Date:ok]</cols>

<panes>
  <!-- Primary: Bar for Revenue -->
  <pane>
    <mark class='Bar' />
    <encodings>
      <color column='[ds].[none:Category:nk]' />
    </encodings>
  </pane>

  <!-- Secondary: Line for Profit Margin, synchronized axis -->
  <pane id='1' y-axis-name='[ds].[sum:Profit Margin:qk]' y-index='1'>
    <mark class='Line' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-color' value='#e15759' />
      </style-rule>
    </style>
  </pane>
</panes>

<!-- To synchronize the axes, add to worksheet-level style: -->
<style>
  <style-rule element='axis'>
    <encoding attr='space'
              field='[ds].[sum:Profit Margin:qk]'
              field-type='quantitative'
              synchronized='true'
              type='space' />
  </style-rule>
</style>
```

#### Bullet Graph

A dual-axis chart: the primary pane shows a `Bar` for the actual value; the secondary shows a `Circle` or `Line` for the target. Reference lines/bands encode the performance ranges (poor/satisfactory/good).

```xml
<rows>([ds].[sum:Actual Revenue:qk] + [ds].[sum:Target Revenue:qk])</rows>
<cols>[ds].[none:Region:nk]</cols>

<panes>
  <!-- Primary: thin bar = actual value -->
  <pane>
    <mark class='Bar' />
    <style>
      <style-rule element='mark'>
        <format attr='size'       value='0.35' />
        <format attr='mark-color' value='#222222' />
      </style-rule>
    </style>
  </pane>

  <!-- Secondary: circle/line = target marker -->
  <pane id='1' y-axis-name='[ds].[sum:Target Revenue:qk]' y-index='1'>
    <mark class='Circle' />
    <style>
      <style-rule element='mark'>
        <format attr='size'       value='0.6' />
        <format attr='mark-color' value='#cc0000' />
      </style-rule>
    </style>
    <!-- Reference bands for poor/ok/good regions -->
    <reference-line axis-column='[ds].[sum:Target Revenue:qk]'
                    formula='constant'
                    id='band0'
                    scope='per-cell'
                    type='band'
                    value-column='[ds].[avg:Good Threshold:qk]' />
  </pane>
</panes>
```

#### Pareto Chart

A dual-axis chart: the primary pane uses `Bar` for individual counts (sorted descending); the secondary pane uses `Line` for a cumulative percentage calculated field.

```xml
<!-- Calc: [Cumulative %] = RUNNING_SUM(SUM([Count])) / TOTAL(SUM([Count])) -->

<rows>([ds].[cnt:Issues:qk] + [ds].[usr:Cumulative %:qk])</rows>
<cols>[ds].[none:Defect Type:nk]</cols>

<sorts>
  <!-- Sort bars descending by count -->
  <sort class='aggregate' column='[ds].[none:Defect Type:nk]'
        direction='descending' using='[ds].[cnt:Issues:qk]' />
</sorts>

<panes>
  <!-- Primary: descending bars -->
  <pane>
    <mark class='Bar' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-color' value='#4e79a7' />
      </style-rule>
    </style>
  </pane>

  <!-- Secondary: cumulative % line -->
  <pane id='1' y-axis-name='[ds].[usr:Cumulative %:qk]' y-index='1'>
    <mark class='Line' />
    <style>
      <style-rule element='mark'>
        <format attr='mark-color' value='#e15759' />
      </style-rule>
    </style>
  </pane>
</panes>
```

#### Lollipop Chart

A dual-axis chart: the primary pane uses `GanttBar` marks as the stems (thin lines from zero to the value); the secondary pane uses `Circle` marks as the dots at the top. Both panes share the same measure so their axes can be synchronized.

```xml
<rows>([ds].[sum:Revenue:qk] + [ds].[sum:Revenue:qk])</rows>
<cols>[ds].[none:Category:nk]</cols>

<panes>
  <!-- Primary: thin GanttBar stems from zero -->
  <pane>
    <mark class='GanttBar' />
    <style>
      <style-rule element='mark'>
        <format attr='size'       value='0.05' />   <!-- very thin -->
        <format attr='mark-color' value='#4e79a7' />
      </style-rule>
    </style>
  </pane>

  <!-- Secondary: circle dots at the value, synchronized -->
  <pane id='1' y-axis-name='[ds].[sum:Revenue:qk]' y-index='1'>
    <mark class='Circle' />
    <encodings>
      <color column='[ds].[none:Category:nk]' />
    </encodings>
    <style>
      <style-rule element='mark'>
        <format attr='size' value='0.6' />
      </style-rule>
    </style>
  </pane>
</panes>

<!-- Synchronize axes so stems and dots line up -->
<style>
  <style-rule element='axis'>
    <encoding attr='space' field='[ds].[sum:Revenue:qk]'
              field-type='quantitative' synchronized='true' type='space' />
  </style-rule>
</style>
```

---

### Advanced: computed chart types

Some chart types are not native Tableau mark primitives. They are built from standard marks combined with calculated fields that pre-compute the geometry.

#### Radar / Spider Chart

Tableau has no native radar mark. A radar chart is built by:
1. Creating a calculated field for each axis's **angle** using `SIN`/`COS` and the metric index
2. Computing X and Y coordinates per metric per data point
3. Using `Line` marks on a scatter plot (measures on both axes) with a `<path>` encoding to connect the dots in order

```xml
<!-- Required calculated fields:
  [Axis Index]   = index of the metric (0, 1, 2, … n-1)
  [Angle]        = 2 * PI() * [Axis Index] / [Total Axes]
  [Scaled Value] = [Raw Value] / [Max Value]   -- normalize to 0..1
  [X]            = [Scaled Value] * SIN([Angle])
  [Y]            = [Scaled Value] * COS([Angle])
  [Path Order]   = [Axis Index]  -- controls line segment order
-->

<rows>[ds].[usr:Y:qk]</rows>
<cols>[ds].[usr:X:qk]</cols>

<pane>
  <mark class='Line' />
  <encodings>
    <color  column='[ds].[none:Entity:nk]' />
    <path   column='[ds].[none:Path Order:ok]' />   <!-- connects dots in order -->
    <detail column='[ds].[none:Metric Name:nk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='line-interpolation' value='linear' />
    </style-rule>
  </style>
</pane>
```

#### Sankey Diagram

A Sankey is built by generating Bezier curve sample points as a data source. The workflow:
1. Create a calculated field for `T` (parameter 0 → 1 across ~50 sample points)
2. Compute X and Y positions of the curve using cubic Bezier interpolation
3. Use `Line` marks with a `<path>` encoding that orders the sample points

```xml
<!-- Required calculated fields:
  [T]           = parameter or INDEX() / 50
  [Source X]    = 0
  [Target X]    = 1
  [Source Y]    = band center of the source node
  [Target Y]    = band center of the target node
  [Curve X]     = [Source X] * (1-T)^3 + 3*(T/3)*(1-T)^2 + ... Bezier interpolation
  [Curve Y]     = [Source Y] * (1-T) + [Target Y] * T  (simplified)
  [Path ID]     = WINDOW_SUM(MAX([Flow ID]))  -- groups points per flow
-->

<rows>[ds].[usr:Curve Y:qk]</rows>
<cols>[ds].[usr:Curve X:qk]</cols>

<pane>
  <mark class='Line' />
  <encodings>
    <color   column='[ds].[none:Source Node:nk]' />
    <path    column='[ds].[none:T:ok]' />
    <detail  column='[ds].[none:Path ID:nk]' />
    <size    column='[ds].[sum:Flow Volume:qk]' />
  </encodings>
  <style>
    <style-rule element='mark'>
      <format attr='mark-transparency' value='150' />
    </style-rule>
  </style>
</pane>
```

> Sankey diagrams require the underlying data source to be pre-expanded with one row per curve sample point, typically done outside Tableau (in Python, SQL, or a Hyper prep flow) before ingestion.

#### Motion Chart

Any mark type combined with the **Pages shelf**. The Pages shelf is stored as a `<pages>` element inside `<view>`, alongside `<rows>` and `<cols>`. Tableau renders a slider/animation control for the page field.

```xml
<view>
  <datasource-dependencies datasource='...' />
  <pages>
    <!-- Field on the Pages shelf — usually a date or sequential dimension -->
    <column>[ds].[none:Year:ok]</column>
  </pages>
  <filter .../>
  <rows>[ds].[sum:Revenue:qk]</rows>
  <cols>[ds].[sum:Units:qk]</cols>
</view>

<pane>
  <mark class='Circle' />
  <encodings>
    <color  column='[ds].[none:Region:nk]' />
    <size   column='[ds].[sum:Population:qk]' />
    <detail column='[ds].[none:Country:nk]' />
  </encodings>
</pane>
```

The `<pages>` element contains a `<column>` child whose text is the field reference. Tableau steps through each distinct value of the pages field as a separate "frame" of the animation.

---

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
