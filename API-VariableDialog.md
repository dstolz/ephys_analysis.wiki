`VariableDialog` is the small window that edits [dataset variables](API-DatasetVariables): a grid with a row per dataset and a column per variable. Click a column to edit its definition on the right (label, name, units, type and description, shared by every dataset), and type each dataset's value in its cell; an empty cell means the dataset does not have the variable. **Use a variable from other datasets...** adds one already in use elsewhere, with its name, label and units, so one variable keeps one name across datasets. The pipeline app opens it from the Project tab's **Variables...** button and **Dataset → Variables...** ([Project tab](Project-Tab#dataset-variables)), the analysis app from its Data tab, and the dataset browser from its table ([Editing variables](Dataset-Browser#editing-variables)).

Every rule is `DatasetVariables`', and the window only holds the pending edit, so nothing reaches the datasets until **OK**. It does not block: the caller writes the result in `OnDone`, which gets `[]` when the window is canceled, closed or changes nothing, else the new set of each dataset (`R.sets`), the variables renamed (`R.renamed`) and which datasets changed (`R.changed`). The caller then stores `R.sets{k}` with `Renamed=R.renamed{k}` where `R.changed(k)`. A script rarely needs the window, since `ds.setVariables` and [`writeManifestVariables`](API-Functions#writemanifestvariables) do the same without one.

```matlab
dlg = VariableDialog({d.Variables}, DatasetVariables.vocabulary({P.Datasets.Variables}), ...
    Labels=[d.Name], OnDone=@(r) apply(r));     % d: the datasets to edit, P: their project
% in apply(r), for each k in find(r.changed):
%     d(k).setVariables(r.sets{k}, Renamed=r.renamed{k});  d(k).writeManifest();
```

**Source:** [`pipeline/VariableDialog.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/VariableDialog.m)

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/VariableDialog.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/VariableDialog.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [VariableDialog.VariableDialog](#variabledialogvariabledialog)
  - [VariableDialog.cancel](#variabledialogcancel)
  - [VariableDialog.clearColumn](#variabledialogclearcolumn)
  - [VariableDialog.delete](#variabledialogdelete)
  - [VariableDialog.describe](#variabledialogdescribe)
  - [VariableDialog.fillColumn](#variabledialogfillcolumn)
  - [VariableDialog.newVariable](#variabledialognewvariable)
  - [VariableDialog.ok](#variabledialogok)
  - [VariableDialog.removeVariable](#variabledialogremovevariable)
  - [VariableDialog.select](#variabledialogselect)
  - [VariableDialog.setDescription](#variabledialogsetdescription)
  - [VariableDialog.setLabel](#variabledialogsetlabel)
  - [VariableDialog.setName](#variabledialogsetname)
  - [VariableDialog.setType](#variabledialogsettype)
  - [VariableDialog.setUnits](#variabledialogsetunits)
  - [VariableDialog.setValue](#variabledialogsetvalue)
  - [VariableDialog.useExisting](#variabledialoguseexisting)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Fig` |  | SetAccess=private | the uifigure |
| `Ctl` | = `struct()` | SetAccess=private | the controls |
| `Defs` |  | SetAccess=private | struct column, one per grid column (see emptyDef) |
| `Cells` | `string` = `strings(0, 0)` | SetAccess=private | M x K: the text of each cell ("" = not set) |
| `Current` | `(1,1) double` = `0` | SetAccess=private | the column whose definition is shown (0 = none) |
| `OnDone` | = `[]` |  | called once as OnDone(result) when the window closes |
| `ErrorText` |  | Dependent | the inline message ("" when none) |
| `Sets` | = `{}` | Access=private | 1 x M cell, the targets' sets as given |
| `Labels` | `(1,:) string` | Access=private | 1 x M names of the targets |
| `Vocabulary` |  | Access=private | struct column, DatasetVariables.vocabulary |
| `Noun` | `(1,1) string` = `"dataset"` | Access=private |  |
| `Original` | = `{}` | Access=private | M x K cell: the value each cell was opened with ([] when none) |
| `Edited` | `logical` = `false(0, 0)` | Access=private | M x K: typed since the window opened |
| `NextId` | `(1,1) double` = `1` | Access=private |  |
| `Done` | `(1,1) logical` = `false` | Access=private |  |
| `ErrorColor` | = `[0.75 0.1 0.1]` | Constant, Access=private |  |
| `NoticeColor` | = `[0.35 0.35 0.35]` | Constant, Access=private |  |
| `TypeItems` | = `{'Automatic', 'Number', 'Text'}` | Constant, Access=private |  |
| `TypeData` | = `{'auto', 'number', 'text'}` | Constant, Access=private |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = VariableDialog(sets, vocabulary, opts)`](#variabledialogvariabledialog) | Edit the variables of one or more datasets in a grid: a row per dataset, a column per variable. |

#### Public methods

| Method | Description |
| --- | --- |
| [`cancel(obj)`](#variabledialogcancel) |  |
| [`clearColumn(obj, col)`](#variabledialogclearcolumn) | Empty every cell of a column (default: the current one): no target keeps the variable. |
| [`delete(obj)`](#variabledialogdelete) |  |
| [`fillColumn(obj, text, col)`](#variabledialogfillcolumn) | Type TEXT in every cell of a column (default: the current one). |
| [`newVariable(obj, label)`](#variabledialognewvariable) | Add a column for a new variable and show its definition; LABEL (optional) fills the label. |
| [`ok(obj)`](#variabledialogok) | Check everything, then hand the new sets to OnDone and close; problems stay in the window. |
| [`removeVariable(obj, j)`](#variabledialogremovevariable) | Take column J (default: the current one) out: the variable is removed from every target on OK. |
| [`select(obj, j)`](#variabledialogselect) | Show the definition of column J. |
| [`setDescription(obj, text)`](#variabledialogsetdescription) |  |
| [`setLabel(obj, text)`](#variabledialogsetlabel) | The current variable's label; its name follows while you have not typed one. |
| [`setName(obj, text)`](#variabledialogsetname) | The current variable's name, as typed; "" hands it back to the label's suggestion. |
| [`setType(obj, type)`](#variabledialogsettype) | "auto", "number" or "text" for the current variable; every value is read again by it. |
| [`setUnits(obj, text)`](#variabledialogsetunits) |  |
| [`setValue(obj, row, col, text)`](#variabledialogsetvalue) | Type TEXT in cell (ROW, COL); COL is a column index or a variable's name. "" clears it. |
| [`useExisting(obj, name)`](#variabledialoguseexisting) | Add a column for variable NAME of the vocabulary (its name, label, units, description, type). |

#### Static methods

| Method | Description |
| --- | --- |
| [`text = describe(added, labels, noun)`](#variabledialogdescribe) | What an OK did, for a status line: TEXT = VariableDialog.describe(ADDED, LABELS, NOUN). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `addDef(obj, d)` | private |  |
| `build(obj, parent, visible)` | private |  |
| `[v, ok, why] = cellValue(obj, k, j)` | private | The value of cell (K, J) as OK would save it ([] when empty). |
| `tf = columnIsText(obj, j)` | private | Automatic type: text when any typed value does not read as a number. |
| `j = columnOf(obj, col)` | private |  |
| `t = effectiveType(obj, j)` | private |  |
| `d = emptyDef(obj)` | private |  |
| `finish(obj, r)` | private |  |
| `followLabel(obj, j)` | private | The name suggested from the label (while the name is the label's). |
| `t = knownText(obj, d)` | private | How the variable is used on other datasets, when it is. |
| `loadSets(obj)` | private | A column per variable of any target (first-seen order), the cells from their values. |
| `j = need(obj)` | private |  |
| `onCellEdit(obj, evt)` | private |  |
| `onCellSelect(obj, evt)` | private |  |
| `onLabelTyping(obj, text)` | private | As the label is typed: the suggested name and the column's heading follow. |
| `onPickExisting(obj, src)` | private |  |
| `refresh(obj)` | private |  |
| `[r, why] = result(obj)` | private | The new sets, or why OK cannot save (a string column). |
| `showMessage(obj, lines, color)` | private |  |

#### Method details

##### VariableDialog.VariableDialog

```matlab
obj = VariableDialog(sets, vocabulary, opts)
```

Edit the variables of one or more datasets in a grid: a row per dataset, a column per variable.

Source: [pipeline/VariableDialog.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/VariableDialog.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sets` | `cell` | *(required)* |  |
| `vocabulary` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Labels` | `string` | `strings(1, 0)` |  |
| `OnDone` |  | `[]` |  |
| `Parent` |  | `[]` |  |
| `Visible` | `(1,1) logical` | `true` |  |
| `Noun` | `(1,1) string` | `"dataset"` |  |

<details><summary>Help text</summary>

```text
  A small modal window over a set of targets (datasets). The grid has
  a row per target and a column per variable; a cell holds that
  target's value (a number or text), and an empty cell means the
  target does not have the variable. Click a column to edit its
  definition on the right: the label people read ("Probe Depth"), the
  name data structures use (probeDepth), the units and a
  description, shared by every target. While the name is left alone
  it follows the label (DatasetVariables.suggestName); once you type
  a name of your own it stays. Every rule is DatasetVariables'; the
  window only holds the pending edit, and nothing reaches the targets
  until OK.

    dlg = VariableDialog({ds.Variables}, DatasetVariables.vocabulary({P.Datasets.Variables}), ...
        Labels=[ds.Name], Parent=app.Fig, OnDone=@(r) apply(r));

  SETS is a cell array of the targets' current sets (DatasetVariables:
  a struct of entries, struct() for none), one per target.
  VOCABULARY is the variables in use elsewhere
  (DatasetVariables.vocabulary), offered under Use existing so one
  variable keeps one name, label and units across datasets. Options:
    Labels   string array naming the targets, one per set (the grid's
             rows; default "dataset 1", ...)
    OnDone   called once as OnDone(R) when the window closes
    Parent   the uifigure to center on ([] = none)
    Visible  false builds the window hidden (tests)
    Noun     what a target is, for the texts (default "dataset")

  The window is modal but does not block (no uiwait): the caller
  writes the result in OnDone. R is [] when the window is canceled,
  closed, or OK changes no target; otherwise a struct:
    sets     1 x M cell, the new set of each target (in SETS order;
             entries without created/updated: the writer stamps them)
    renamed  1 x M cell, each a [k x 2] string (old name, new name)
             of the target's variables renamed
    changed  1 x M logical: the targets whose set changed
  so the caller writes R.sets{k} with Renamed=R.renamed{k} where
  R.changed(k) (EphysDataset.setVariables, writeManifestVariables).

  The Type of a variable is Automatic (a number when every value
  typed reads as a number, else text), Number or Text. A value the
  window was opened with stays as it was (a text "007" stays text)
  until it is typed again or the type is chosen by hand.

  Properties (read-only): Fig, Ctl (the controls), Defs (the
  variables shown, one per column), Cells (the grid's text, M x K),
  Current (the column whose definition is shown, 0 for none),
  ErrorText. Methods, the same paths as the controls: newVariable,
  useExisting, removeVariable, select, setLabel, setName, setUnits,
  setType, setDescription, setValue, fillColumn, clearColumn, ok,
  cancel. VariableDialog.describe(ADDED, LABELS) words what an OK
  did for a status line. Opened by EphysPipelineApp (onEditVariables),
  EphysFigGenApp (Data tab) and DatasetBrowser (editVariables).

  See also DatasetVariables, writeManifestVariables, TagDialog.

Constructor:
  The window over the sets SETS (a cell, one per target).
    dlg = VariableDialog(SETS, VOCABULARY, Labels=, OnDone=, Parent=, Visible=, Noun=)
```

</details>

##### VariableDialog.cancel

```matlab
cancel(obj)
```

##### VariableDialog.clearColumn

```matlab
clearColumn(obj, col)
```

Empty every cell of a column (default: the current one): no target keeps the variable.

##### VariableDialog.delete

```matlab
delete(obj)
```

##### VariableDialog.describe

```matlab
text = describe(added, labels, noun)
```

What an OK did, for a status line: TEXT = VariableDialog.describe(ADDED, LABELS, NOUN).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `added` | `cell` | *(required)* |  |
| `labels` | `(1,:) string` | *(required)* |  |
| `noun` | `(1,1) string` | `"dataset"` |  |

<details><summary>Help text</summary>

```text
  ADDED is a cell, the history rows each target's write added
  (EphysDataset.setVariables, writeManifestVariables), LABELS
  the targets' names. TEXT is "Variables of recA: probeDepth
  created, cohort updated." for one target, "Variables of 3
  datasets: 3 created, 1 updated, 2 removed." for more, or
  "No variable changed."
```

</details>

##### VariableDialog.fillColumn

```matlab
fillColumn(obj, text, col)
```

Type TEXT in every cell of a column (default: the current one).

##### VariableDialog.newVariable

```matlab
newVariable(obj, label)
```

Add a column for a new variable and show its definition; LABEL (optional) fills the label.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `label` | `(1,1) string` | `""` |  |

##### VariableDialog.ok

```matlab
ok(obj)
```

Check everything, then hand the new sets to OnDone and close; problems stay in the window.

##### VariableDialog.removeVariable

```matlab
removeVariable(obj, j)
```

Take column J (default: the current one) out: the variable is removed from every target on OK.

##### VariableDialog.select

```matlab
select(obj, j)
```

Show the definition of column J.

##### VariableDialog.setDescription

```matlab
setDescription(obj, text)
```

##### VariableDialog.setLabel

```matlab
setLabel(obj, text)
```

The current variable's label; its name follows while you have not typed one.

##### VariableDialog.setName

```matlab
setName(obj, text)
```

The current variable's name, as typed; "" hands it back to the label's suggestion.

##### VariableDialog.setType

```matlab
setType(obj, type)
```

"auto", "number" or "text" for the current variable; every value is read again by it.

##### VariableDialog.setUnits

```matlab
setUnits(obj, text)
```

##### VariableDialog.setValue

```matlab
setValue(obj, row, col, text)
```

Type TEXT in cell (ROW, COL); COL is a column index or a variable's name. "" clears it.

##### VariableDialog.useExisting

```matlab
useExisting(obj, name)
```

Add a column for variable NAME of the vocabulary (its name, label, units, description, type).
