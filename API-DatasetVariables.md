`DatasetVariables` holds every rule about dataset variables: values you record on a dataset by hand, such as the probe's depth, a drug dose or a cohort number. Each variable has a **name** for code (`probeDepth`, a valid MATLAB name), a **label** for people (`"Probe Depth"`), a **value** (one finite number or one text), optional **units** and **description**, and when it was created and last changed. A dataset's variables are a *set*: a struct with a field per name, kept in the dataset's manifest with a history of when each variable changed and by whom (never what it held). Like tags, variables are metadata only: no step computes with them, and every output written after they are set carries them (`variables`, a struct of the values; `variableInfo`, a table of the definitions; a `var_<name>` column in tables of datasets and units).

It is a static class that works on sets and knows nothing of datasets, so `EphysDataset.setVariables`, [`writeManifestVariables`](API-Functions#writemanifestvariables), the [variable window](API-VariableDialog) and the outputs all go through it. A bad entry errors (`DatasetVariables:BadName`, `:BadValue`, ...), and so do two names that differ only in case (`:Duplicate`). See [Working with datasets](Working-with-Datasets#dataset-variables) for the scripted side, the [Project tab](Project-Tab#dataset-variables) for the app side, and [Analysis scripting](Analysis-Scripting#dataset-variables) for where the analysis outputs carry them.

```matlab
s = ds.Variables;                                                   % struct() when there are none
s.probeDepth = DatasetVariables.entry("Probe Depth", 1200, Units="µm");
ds.setVariables(s);                                                 % checked whole and logged
ds.writeManifest();                                                 % saved
DatasetVariables.values(ds.Variables)                               % struct: probeDepth = 1200
DatasetVariables.toText(ds.Variables)                               % "probeDepth = 1200 µm"
DatasetVariables.suggestName("Probe depth (µm)")                    % "probeDepthUm"
T = DatasetVariables.columns({P.Datasets.Variables});               % a var_<name> column each, a row per dataset
```

**Source:** [`pipeline/DatasetVariables.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/DatasetVariables.m)

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/DatasetVariables.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/DatasetVariables.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [DatasetVariables.DatasetVariables](#datasetvariablesdatasetvariables)
  - [DatasetVariables.checkLabel](#datasetvariableschecklabel)
  - [DatasetVariables.checkName](#datasetvariablescheckname)
  - [DatasetVariables.columns](#datasetvariablescolumns)
  - [DatasetVariables.displayLabel](#datasetvariablesdisplaylabel)
  - [DatasetVariables.emptyHistory](#datasetvariablesemptyhistory)
  - [DatasetVariables.entry](#datasetvariablesentry)
  - [DatasetVariables.fromInfo](#datasetvariablesfrominfo)
  - [DatasetVariables.historyCell](#datasetvariableshistorycell)
  - [DatasetVariables.info](#datasetvariablesinfo)
  - [DatasetVariables.names](#datasetvariablesnames)
  - [DatasetVariables.parse](#datasetvariablesparse)
  - [DatasetVariables.parseHistory](#datasetvariablesparsehistory)
  - [DatasetVariables.parseValue](#datasetvariablesparsevalue)
  - [DatasetVariables.require](#datasetvariablesrequire)
  - [DatasetVariables.stamp](#datasetvariablesstamp)
  - [DatasetVariables.suggestLabel](#datasetvariablessuggestlabel)
  - [DatasetVariables.suggestName](#datasetvariablessuggestname)
  - [DatasetVariables.toText](#datasetvariablestotext)
  - [DatasetVariables.typeOf](#datasetvariablestypeof)
  - [DatasetVariables.update](#datasetvariablesupdate)
  - [DatasetVariables.user](#datasetvariablesuser)
  - [DatasetVariables.values](#datasetvariablesvalues)
  - [DatasetVariables.valueText](#datasetvariablesvaluetext)
  - [DatasetVariables.vocabulary](#datasetvariablesvocabulary)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `ColumnPrefix` | = `"var_"` | Constant | tables: one column per variable, var_&lt;name&gt; |
| `MaxNameLength` | = `namelengthmax - 4` | Constant | so var_&lt;name&gt; is a valid table column name too |
| `MaxLabelLength` | = `80` | Constant |  |
| `MaxUnitsLength` | = `20` | Constant |  |
| `MaxTextLength` | = `500` | Constant | a text value |
| `MaxDescriptionLength` | = `1000` | Constant |  |
| `Fields` | = `["label" "value" "units" "description"]` | Constant | what a person edits; created/updated are kept here |
| `Actions` | = `["created" "updated" "renamed" "removed"]` | Constant |  |
| `DisplayDelimiter` | = `"; "` | Constant | toText: table cells |
| `TimeFormat` | = `'yyyy-MM-dd HH:mm:ss'` | Constant |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = DatasetVariables()`](#datasetvariablesdatasetvariables) | Every rule about dataset variables: what one is, how a dataset's set is kept, changed, logged and put in the outputs. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`[ok, why] = checkLabel(label)`](#datasetvariableschecklabel) | Whether LABEL can be a variable's label: one line of 1 to MaxLabelLength characters. |
| [`[ok, why] = checkName(name, taken)`](#datasetvariablescheckname) | Whether NAME can name a variable: [OK, WHY] = checkName(NAME, TAKEN). |
| [`T = columns(sets, opts)`](#datasetvariablescolumns) | A column per variable for a table of datasets: T = columns(SETS), one row per set. |
| [`t = displayLabel(label, units)`](#datasetvariablesdisplaylabel) | "Probe Depth (µm)": the label with its units, or the label alone. |
| [`h = emptyHistory()`](#datasetvariablesemptyhistory) | A history with no rows (0x1 struct, every field). |
| [`e = entry(label, value, opts)`](#datasetvariablesentry) | One variable's entry, checked: E = entry(LABEL, VALUE, Units=, Description=, Created=, Updated=). |
| [`s = fromInfo(T)`](#datasetvariablesfrominfo) | The set back from an info table (info's columns); never errors. |
| [`c = historyCell(h)`](#datasetvariableshistorycell) | The history as jsonencode should see it: a cell column, so one row is still a JSON list. |
| [`T = info(s)`](#datasetvariablesinfo) | The definitions as a table: Name, Label, Value, Units, Description, Created, Updated. |
| [`n = names(s)`](#datasetvariablesnames) | The names of a set, a string row (in its order). |
| [`[s, bad] = parse(raw)`](#datasetvariablesparse) | A set from what jsondecode read (the manifest's "variables"); never errors. |
| [`h = parseHistory(raw)`](#datasetvariablesparsehistory) | The history from what jsondecode read (the manifest's "variable_history"); never errors. |
| [`[value, ok, why] = parseValue(text, type)`](#datasetvariablesparsevalue) | A value from what a person typed: [VALUE, OK, WHY] = parseValue(TEXT, TYPE). |
| [`s = require(s)`](#datasetvariablesrequire) | A set checked whole: S = require(S); errors on any bad entry. |
| [`t = stamp()`](#datasetvariablesstamp) | Now, as the manifest writes times ("yyyy-MM-dd HH:mm:ss"). |
| [`label = suggestLabel(name)`](#datasetvariablessuggestlabel) | A label made from a variable name: "probeDepth" -&gt; "Probe Depth". |
| [`name = suggestName(label, taken)`](#datasetvariablessuggestname) | A valid, unused variable name made from a label: lower camel case. |
| [`t = toText(s, delimiter)`](#datasetvariablestotext) | The set as one line for a table cell: "probeDepth = 1200 µm; cohort = 3" ("" for none). |
| [`t = typeOf(v)`](#datasetvariablestypeof) | "number" or "text" ("" for no value). |
| [`[s, h, added] = update(old, h, new, opts)`](#datasetvariablesupdate) | The new set, with created/updated stamps, and its history rows: [S, H, ADDED] = update(OLD, H, NEW, ...). |
| [`u = user()`](#datasetvariablesuser) | The computer's user name ("" when unknown). |
| [`v = values(s)`](#datasetvariablesvalues) | The values alone: a struct with a field per name (S.probeDepth = 1200); struct() when none. |
| [`s = valueText(v)`](#datasetvariablesvaluetext) | A value as text: a number with up to 15 significant digits, text as it is, "" for none. |
| [`V = vocabulary(sets)`](#datasetvariablesvocabulary) | The variables in use across sets: a struct column with name, label, units, description, type and count. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `chg = changedFields(was, e)` | private, Static |  |
| `r = historyRow(action, name, time, user, previousName, changed)` | private, Static |  |
| `s = text1(v, id, what)` | private, Static |  |

#### Method details

##### DatasetVariables.DatasetVariables

```matlab
obj = DatasetVariables()
```

Every rule about dataset variables: what one is, how a dataset's set is kept, changed, logged and put in the outputs.

Source: [pipeline/DatasetVariables.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/DatasetVariables.m)

<details><summary>Help text</summary>

```text
  A variable is a value the user records on a dataset: the probe's
  depth, a drug dose, a cohort number. Each has
    name         the name data structures use: a valid MATLAB name
                 of at most MaxNameLength characters (probeDepth).
                 Two variables of a dataset never share a name, not
                 even in another case (probeDepth, ProbeDepth)
    label        the name people read ("Probe Depth"), 1 to
                 MaxLabelLength characters on one line
    value        a finite real number (a double scalar) or text (a
                 string scalar, at most MaxTextLength characters)
    units        optional ("µm"), "" for none
    description  optional text, "" for none
    created, updated   when the variable was made and last changed
                 ("yyyy-MM-dd HH:mm:ss")
  The value is a number or text by what it holds; there is no other
  type. A number typed as text ("1200") is text.

  A set (the variables of one dataset) is a scalar struct with a field
  per name, each field an entry struct (label, value, units,
  description, created, updated), in the order they were made;
  struct() when there are none. jsonencode writes it as the
  manifest's "variables" object; parse reads it back.

  The history is a struct column, oldest first, one row per change,
  kept as the manifest's "variable_history" list. Fields:
    time           when ("yyyy-MM-dd HH:mm:ss")
    action         "created" | "updated" | "renamed" | "removed"
    name           the variable's name (after a rename, the new one)
    previous_name  the name before a rename ("" otherwise)
    changed        what an update or a rename changed: a cell row of
                   "name", "label", "value", "units", "description"
                   ({} for created and removed)
    user           who changed it (the computer's user name)
  The history says that a variable changed and when, never what it
  held: only the latest value is kept anywhere (the set). update
  makes the rows; nothing else writes them, so the history of a
  dataset is complete.

  Outputs carry a dataset's variables three ways: a struct of values
  (values: S.probeDepth = 1200, in MAT files and the analysis
  structs), a table of their definitions (info: Name, Label, Value,
  Units, Description, Created, Updated) and, in tables of datasets or
  units, a column per variable named ColumnPrefix + name
  (var_probeDepth) with its label and units in the table's
  VariableDescriptions and VariableUnits (columns). The prefix keeps
  them apart from every other column (subject, depth, tags, ...).

  DatasetVariables holds every rule; the dialog (VariableDialog), the
  writer (writeManifestVariables), EphysDataset and the outputs call it
  and hold none of their own. It never sees a dataset: it works on
  sets and histories.

  Error ids: DatasetVariables:BadName, :BadLabel, :BadValue, :BadUnits,
  :BadDescription, :Duplicate (two variables of one set with a name
  that differs only in case), :BadInput.

  Reading text:      suggestName, suggestLabel, checkName, checkLabel,
                     parseValue, valueText, typeOf
  One set:           entry, require, parse, parseHistory, update,
                     values, info, toText, displayLabel, names
  Several sets:      columns, vocabulary
  History:           emptyHistory, historyCell, stamp, user

  Example
    s = DatasetVariables.require(struct('probeDepth', ...
        DatasetVariables.entry("Probe Depth", 1200, Units="µm")));
    [s, h] = DatasetVariables.update(struct(), DatasetVariables.emptyHistory(), s);
    DatasetVariables.values(s)        % struct('probeDepth', 1200)
    DatasetVariables.suggestName("Probe Depth (µm)")   % "probeDepthUm"

  See also writeManifestVariables, VariableDialog, EphysDataset.setVariables.
```

</details>

##### DatasetVariables.checkLabel

```matlab
[ok, why] = checkLabel(label)
```

Whether LABEL can be a variable's label: one line of 1 to MaxLabelLength characters.

##### DatasetVariables.checkName

```matlab
[ok, why] = checkName(name, taken)
```

Whether NAME can name a variable: [OK, WHY] = checkName(NAME, TAKEN).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` |  | *(required)* |  |
| `taken` |  | `strings(1, 0)` |  |

<details><summary>Help text</summary>

```text
  A valid MATLAB name (isvarname: a letter first, then
  letters, digits and underscores, not a keyword) of at most
  MaxNameLength characters, not in TAKEN in any case. WHY is
  "" when OK, else a sentence.
```

</details>

##### DatasetVariables.columns

```matlab
T = columns(sets, opts)
```

A column per variable for a table of datasets: T = columns(SETS), one row per set.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sets` | `cell` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Rows` |  | `"all"` |  |

<details><summary>Help text</summary>

```text
  SETS is a cell (one set per row; an info table is taken
  too, fromInfo). T has a column per name
  used in any set, ColumnPrefix + name (var_probeDepth), in
  the order they first appear. A name holding numbers in
  every set that has it is a double column (NaN where a set
  lacks it); otherwise a string column (missing where a set
  lacks it; numbers as valueText). VariableDescriptions holds
  each one's label (the first set's that has it) and
  VariableUnits its units. A table with no columns when no
  set has a variable.
  T = columns(SETS, Rows=IDX) gives a row per element of IDX
  (indices into SETS), so a table of units takes the columns
  of each unit's dataset: columns(SETS, Rows=datasetOfUnit).
```

</details>

##### DatasetVariables.displayLabel

```matlab
t = displayLabel(label, units)
```

"Probe Depth (µm)": the label with its units, or the label alone.

##### DatasetVariables.emptyHistory

```matlab
h = emptyHistory()
```

A history with no rows (0x1 struct, every field).

##### DatasetVariables.entry

```matlab
e = entry(label, value, opts)
```

One variable's entry, checked: E = entry(LABEL, VALUE, Units=, Description=, Created=, Updated=).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `label` |  | *(required)* |  |
| `value` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Units` |  | `""` |  |
| `Description` |  | `""` |  |
| `Created` |  | `""` |  |
| `Updated` |  | `""` |  |

<details><summary>Help text</summary>

```text
  VALUE is a number or text (a number given as text stays
  text: parseValue reads what a person typed). Errors
  DatasetVariables:BadLabel, :BadValue, :BadUnits,
  :BadDescription.
```

</details>

##### DatasetVariables.fromInfo

```matlab
s = fromInfo(T)
```

The set back from an info table (info's columns); never errors.

<details><summary>Help text</summary>

```text
  Rows that are not a valid variable are left out. A set
  (a struct) is returned as it is, so a caller can take
  either.
```

</details>

##### DatasetVariables.historyCell

```matlab
c = historyCell(h)
```

The history as jsonencode should see it: a cell column, so one row is still a JSON list.

##### DatasetVariables.info

```matlab
T = info(s)
```

The definitions as a table: Name, Label, Value, Units, Description, Created, Updated.

<details><summary>Help text</summary>

```text
  Value is a cell column (a number or a string each); the
  others are strings. A row per variable, in the set's order;
  no rows (but every column) when there are none.
```

</details>

##### DatasetVariables.names

```matlab
n = names(s)
```

The names of a set, a string row (in its order).

##### DatasetVariables.parse

```matlab
[s, bad] = parse(raw)
```

A set from what jsondecode read (the manifest's "variables"); never errors.

<details><summary>Help text</summary>

```text
  [S, BAD] = parse(RAW): the entries that are valid (a name,
  a label, a number or text value; checked as require does),
  in the file's order; BAD names those left out (a string
  row). RAW [] or anything not a struct gives struct().
```

</details>

##### DatasetVariables.parseHistory

```matlab
h = parseHistory(raw)
```

The history from what jsondecode read (the manifest's "variable_history"); never errors.

<details><summary>Help text</summary>

```text
  A struct array, or a cell of structs (jsondecode's reading of
  rows whose fields differ). Rows without a time, an action of
  Actions and a name are left out; the others get every field
  of emptyHistory. A struct column, in the file's order.
```

</details>

##### DatasetVariables.parseValue

```matlab
[value, ok, why] = parseValue(text, type)
```

A value from what a person typed: [VALUE, OK, WHY] = parseValue(TEXT, TYPE).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `text` |  | *(required)* |  |
| `type` | `(1,1) string` | `"auto"` | `mustBeMember(type, ["auto" "number" "text"])` |

<details><summary>Help text</summary>

```text
  TYPE "auto" (default) gives a number when TEXT reads as a
  finite real number (str2double: "1200", "-3.5", "1e-3"),
  else the text; "number" requires a number; "text" keeps it
  as text. TEXT is trimmed. A number already (a double
  scalar) is taken as it is under "auto" and "number".
  Empty text gives VALUE = [] with OK true: no value (the
  variable is not set). WHY is "" when OK.
```

</details>

##### DatasetVariables.require

```matlab
s = require(s)
```

A set checked whole: S = require(S); errors on any bad entry.

<details><summary>Help text</summary>

```text
  S is a scalar struct of entries (or struct([]) / [] for none).
  Each entry is made again through entry (so text is a string
  scalar and a number a double) and every name is checked
  (checkName, also against the set's other names). Errors
  DatasetVariables:BadName, :Duplicate and entry's.
```

</details>

##### DatasetVariables.stamp

```matlab
t = stamp()
```

Now, as the manifest writes times ("yyyy-MM-dd HH:mm:ss").

##### DatasetVariables.suggestLabel

```matlab
label = suggestLabel(name)
```

A label made from a variable name: "probeDepth" -&gt; "Probe Depth".

<details><summary>Help text</summary>

```text
  For a script that sets a variable without a label
  (writeManifestVariables). The words of a camel-case or
  underscored name, the first capitalized.
```

</details>

##### DatasetVariables.suggestName

```matlab
name = suggestName(label, taken)
```

A valid, unused variable name made from a label: lower camel case.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `label` |  | *(required)* |  |
| `taken` |  | `strings(1, 0)` |  |

<details><summary>Help text</summary>

```text
  NAME = DatasetVariables.suggestName(LABEL) joins LABEL's words
  (runs of letters and digits; µ reads as u) in lower camel
  case: "Probe Depth" -> "probeDepth", "LFP power" ->
  "lfpPower", "Probe depth (µm)" -> "probeDepthUm". A first
  word in capitals is lowercased whole; the other words keep
  their case after a capital first letter. A name that would
  start with a digit gets an "x" first ("3rd day" ->
  "x3rdDay"). It is cut to MaxNameLength. NAME is "" when
  LABEL holds no letter or digit.
  NAME = suggestName(LABEL, TAKEN) also keeps clear of the
  names in TAKEN (any case), adding a number: "probeDepth2".
```

</details>

##### DatasetVariables.toText

```matlab
t = toText(s, delimiter)
```

The set as one line for a table cell: "probeDepth = 1200 µm; cohort = 3" ("" for none).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | *(required)* |  |
| `delimiter` | `(1,1) string` | `DatasetVariables.DisplayDelimiter` |  |

##### DatasetVariables.typeOf

```matlab
t = typeOf(v)
```

"number" or "text" ("" for no value).

##### DatasetVariables.update

```matlab
[s, h, added] = update(old, h, new, opts)
```

The new set, with created/updated stamps, and its history rows: [S, H, ADDED] = update(OLD, H, NEW, ...).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `old` |  | *(required)* |  |
| `h` |  | *(required)* |  |
| `new` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Renamed` | `string` | `strings(0, 2)` |  |
| `Time` | `(1,1) string` | `DatasetVariables.stamp()` |  |
| `User` | `(1,1) string` | `DatasetVariables.user()` |  |

<details><summary>Help text</summary>

```text
  OLD is the set before, H its history, NEW the set wanted
  (entries as entry makes them; their created/updated are
  ignored). For each name of NEW: not in OLD -> "created";
  in OLD with a label, value, units or description that
  differs -> "updated" (created kept); the same -> kept as it
  was, no row. Names of OLD missing from NEW -> "removed".
  Renamed= ([k x 2] string, old name then new name; a pair
  whose old name is not in OLD or new name not in NEW is
  ignored) turns a removal and a creation into one
  "renamed" row (created kept). S is NEW in NEW's order with
  the stamps set; H gains a row per change (ADDED), in NEW's
  order with the removals last. Options Time= (default
  now), User= (default DatasetVariables.user()). NEW is
  checked first (require): an error changes nothing.
```

</details>

##### DatasetVariables.user

```matlab
u = user()
```

The computer's user name ("" when unknown).

##### DatasetVariables.values

```matlab
v = values(s)
```

The values alone: a struct with a field per name (S.probeDepth = 1200); struct() when none.

##### DatasetVariables.valueText

```matlab
s = valueText(v)
```

A value as text: a number with up to 15 significant digits, text as it is, "" for none.

##### DatasetVariables.vocabulary

```matlab
V = vocabulary(sets)
```

The variables in use across sets: a struct column with name, label, units, description, type and count.

<details><summary>Help text</summary>

```text
  One row per name (the first set's definition that has it),
  in the order they first appear; type "number", "text" or
  "mixed"; count = how many sets hold it. The dialog offers
  them under Use existing, so a variable keeps one name,
  label and units across datasets.
```

</details>
