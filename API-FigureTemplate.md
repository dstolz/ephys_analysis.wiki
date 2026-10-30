`FigureTemplate` is a static class that keeps a figure's settings under a name, to give to other figures: everything a `Figures` entry of an analysis config holds except its id, title and whether it is enabled. A template is a JSON file in your templates folder (beside your plot designs; `setFolder` points it at a shared one). Applying one copies its settings once, with no link afterwards. The analysis app's Figures tab applies and saves them; a script uses the methods below. See [Figure templates](Analysis-Scripting#figure-templates).

```matlab
t = FigureTemplate.fromFigure(cfg.Figures(2), Description="raster over PSTH");
FigureTemplate.save(t, "Unit card");                              % <templates folder>/Unit card.json
t = FigureTemplate.load("Unit card");
cfg = cfg.addFigure(FigureTemplate.figureOf(t), Id="card_2");     % as a new figure
```

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [analysis/FigureTemplate.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/FigureTemplate.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [FigureTemplate.FigureTemplate](#figuretemplatefiguretemplate)
  - [FigureTemplate.check](#figuretemplatecheck)
  - [FigureTemplate.export](#figuretemplateexport)
  - [FigureTemplate.figureOf](#figuretemplatefigureof)
  - [FigureTemplate.folder](#figuretemplatefolder)
  - [FigureTemplate.fromFigure](#figuretemplatefromfigure)
  - [FigureTemplate.import](#figuretemplateimport)
  - [FigureTemplate.list](#figuretemplatelist)
  - [FigureTemplate.load](#figuretemplateload)
  - [FigureTemplate.normalize](#figuretemplatenormalize)
  - [FigureTemplate.read](#figuretemplateread)
  - [FigureTemplate.remove](#figuretemplateremove)
  - [FigureTemplate.save](#figuretemplatesave)
  - [FigureTemplate.setFolder](#figuretemplatesetfolder)
  - [FigureTemplate.summary](#figuretemplatesummary)
  - [FigureTemplate.toStruct](#figuretemplatetostruct)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Schema` | = `"ephys-figure-template"` | Constant |  |
| `Version` | = `1` | Constant |  |
| `PrefGroup` | = `"FigureTemplate"` | Constant | AppPrefs: Folder (yours, when you chose one) |
| `IdentityFields` | = `["id" "autoId" "title" "enabled"]` | Constant | what makes a figure that figure: never held by a template, never copied by applying one |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = FigureTemplate()`](#figuretemplatefiguretemplate) | Figures kept as templates of yours: a figure's settings, to apply to other figures. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`issues = check(t, D)`](#figuretemplatecheck) | The analysis config's checks (validate) of template T's figure, with Defaults D. |
| [`export(name, file)`](#figuretemplateexport) | Write your template NAME to FILE (a .json anywhere), to share it. |
| [`fig = figureOf(t)`](#figuretemplatefigureof) | The figure template T gives: its settings, with an automatic id, no title, enabled. |
| [`f = folder()`](#figuretemplatefolder) | Your templates folder. |
| [`t = fromFigure(fig, opts)`](#figuretemplatefromfigure) | Figure FIG (a Figures entry) as a template: every setting but its id, title and enabled. |
| [`[name, t] = import(file, opts)`](#figuretemplateimport) | Copy template FILE into your templates folder; NAME is what it is called there. |
| [`T = list()`](#figuretemplatelist) | Your templates, by name: Name, Description, Summary, Saved, File, Problem. |
| [`t = load(name)`](#figuretemplateload) | Your template NAME (any case), or the template in file NAME (a .json path). |
| [`t = normalize(s, where)`](#figuretemplatenormalize) | A template from a struct (a decoded file); FigureTemplate:Bad names WHERE. |
| [`t = read(file)`](#figuretemplateread) | The template in FILE, named by the file name. |
| [`remove(name)`](#figuretemplateremove) | Delete your template NAME (its file). |
| [`file = save(t, name, opts)`](#figuretemplatesave) | Write template T into your templates folder as NAME (the file NAME.json). |
| [`setFolder(f)`](#figuretemplatesetfolder) | Keep your templates in folder F ("" = the default); e.g. one the lab shares. |
| [`s = summary(fig)`](#figuretemplatesummary) | A figure's shape in a line: "2 x 1: raster, psth; observes units". |
| [`s = toStruct(t)`](#figuretemplatetostruct) | Template T as its file holds it (the current Version; the figure without its identity). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `t = blank()` | Hidden, Static | An empty template: a blank figure, nothing named. |
| `name = checkName(name)` | Hidden, Static | NAME trimmed; FigureTemplate:BadName when it cannot name a template's file. |
| `file = fileOf(name)` | Hidden, Static | The file of your template NAME (any case), "" when there is none. |

#### Method details

##### FigureTemplate.FigureTemplate

```matlab
obj = FigureTemplate()
```

Figures kept as templates of yours: a figure's settings, to apply to other figures.

Source: [analysis/FigureTemplate.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/FigureTemplate.m)

<details><summary>Help text</summary>

```text
  A template is everything a figure is set to in the config -- what it
  observes, its event reference, epoch window and trial selection, its
  page size, the grid with every panel (type, place, options, own
  alignment, layers, text note, overlays, waveform), the spacing, the
  Appearance, the looks remembered from the preview and the Sessions
  settings -- but what makes a figure that figure: its id (and
  whether the id is automatic), its title and whether it is enabled.
  An event reference, window or selection the figure takes from the
  config's Defaults stays "default": a figure the template is applied
  to takes them from its own config's Defaults.

  Applying a template copies its settings into a figure once
  (EphysAnalysisApp.onApplyTemplate). There is no link: a template
  changed later reaches a figure only when it is applied again, so
  apply it to all the figures that should follow it at once.

  Templates are JSON files, one per template, named by their file
  name, in your templates folder (folder) -- beside your plot designs
  (PlotDesign), in the same way. Export writes one anywhere, Import
  copies one into your folder (a colleague's, say).

  Making and keeping
    t = FigureTemplate.fromFigure(FIG)   a figure (a Figures entry) as a template
    f = FigureTemplate.save(t, NAME)     into your folder (Overwrite=true to replace)
    T = FigureTemplate.list()            Name, Description, Summary, Saved, File, Problem
    t = FigureTemplate.load(NAME)        one of yours by name (any case), or a file
    FigureTemplate.remove(NAME)          delete one of yours
    n = FigureTemplate.import(FILE)      copy a template file into your folder
    FigureTemplate.export(NAME, FILE)    write one of yours to FILE
    f = FigureTemplate.folder()          your templates folder; FigureTemplate.setFolder(F)
  Using
    fig = FigureTemplate.figureOf(t)     the figure to apply (no id: automatic)
    I = FigureTemplate.check(t, D)       the config's checks of its figure (validate)
    s = FigureTemplate.summary(FIG)      "2 x 1: raster, psth; observes units"

  A template struct has: name, description, saved (when it was made
  from a figure, "yyyy-MM-dd HH:mm"), from (the id of that figure),
  version (of its file), figure (the figure, normalized: its id "",
  autoId true, title "", enabled true), notes (what reading it
  reported, a string row) and file ("" until saved).

  The file:
    {"schema": "ephys-figure-template", "version": 1, "name": ...,
     "description": ..., "saved": ..., "from": ..., "figure": {...}}
  "figure" is a Figures entry of an analysis config as Save config
  writes it (Inf and NaN as strings), without id, autoId, title and
  enabled (left out when read, if a file holds them).

  Later versions of the code
  A template is read through the code of the day: its figure is
  normalized as a config's figures are (EphysAnalysisConfig
  .normalizeFigure), so a setting added since takes its default and
  a value is coerced as a config's would be. What the code no longer
  knows -- a field dropped or renamed, a template written by a newer
  version -- does not stop it: the field is dropped and named in the
  template's notes (the app shows them). Only a file that is not a
  template, or a value the config itself would refuse, is an error
  (FigureTemplate:Bad). save writes the current Version.

  Errors: FigureTemplate:Bad (not a template), FigureTemplate:Unknown
  (no such template), FigureTemplate:BadName (not a file name),
  FigureTemplate:Exists (one of yours has the name; Overwrite=true).

  See also EphysAnalysisApp, copyFigureSettings, PlotDesign,
  EphysAnalysisConfig.normalizeFigure, EphysAnalysisConfig.figureTemplates.
```

</details>

##### FigureTemplate.check

```matlab
issues = check(t, D)
```

The analysis config's checks (validate) of template T's figure, with Defaults D.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `t` | `(1,1) struct` | *(required)* |  |
| `D` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ISSUES is validate's table (Section, Field, Severity,
  Message) cut to the figure's rows, its Field without the
  figure's id ("panels", "psth_1.options.yLim"). D defaults to
  a new config's Defaults.
```

</details>

##### FigureTemplate.export

```matlab
export(name, file)
```

Write your template NAME to FILE (a .json anywhere), to share it.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `file` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  What is written is the template as this code reads it (the
  current Version).
```

</details>

##### FigureTemplate.figureOf

```matlab
fig = figureOf(t)
```

The figure template T gives: its settings, with an automatic id, no title, enabled.

##### FigureTemplate.folder

```matlab
f = folder()
```

Your templates folder.

<details><summary>Help text</summary>

```text
  Your choice (setFolder), else EphysFigureTemplates beside
  MATLAB's preferences folder (beside EphysPlotDesigns, the
  same for every MATLAB release). With the apps' preferences in
  a file (AppPrefs.useTemporary: tests), a folder beside that
  file.
```

</details>

##### FigureTemplate.fromFigure

```matlab
t = fromFigure(fig, opts)
```

Figure FIG (a Figures entry) as a template: every setting but its id, title and enabled.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` |  |
| `Description` | `(1,1) string` | `""` |  |
| `From` | `(1,1) string` | `string(missing)` |  |

<details><summary>Help text</summary>

```text
  Name= and Description= fill those fields; From= the figure's
  id by default. The figure is normalized (normalizeFigure),
  so a partial figure struct is fine.
```

</details>

##### FigureTemplate.import

```matlab
[name, t] = import(file, opts)
```

Copy template FILE into your templates folder; NAME is what it is called there.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` |  |
| `Overwrite` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  The name is the file's own name field, else its file name;
  Name= gives another. Overwrite=true replaces one of yours.
  T is the template as read (its notes say what was dropped).
```

</details>

##### FigureTemplate.list

```matlab
T = list()
```

Your templates, by name: Name, Description, Summary, Saved, File, Problem.

<details><summary>Help text</summary>

```text
  Summary is summary(figure); Problem is "" for a template that
  reads cleanly, else the reason it cannot be read or the notes
  reading it gave (it can still be applied then).
```

</details>

##### FigureTemplate.load

```matlab
t = load(name)
```

Your template NAME (any case), or the template in file NAME (a .json path).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

##### FigureTemplate.normalize

```matlab
t = normalize(s, where)
```

A template from a struct (a decoded file); FigureTemplate:Bad names WHERE.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | *(required)* |  |
| `where` | `(1,1) string` | `"template"` |  |

<details><summary>Help text</summary>

```text
  What the code does not know is dropped and said in T.notes:
  a newer version, unknown fields of the file or of its figure.
```

</details>

##### FigureTemplate.read

```matlab
t = read(file)
```

The template in FILE, named by the file name.

##### FigureTemplate.remove

```matlab
remove(name)
```

Delete your template NAME (its file).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

##### FigureTemplate.save

```matlab
file = save(t, name, opts)
```

Write template T into your templates folder as NAME (the file NAME.json).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `t` | `(1,1) struct` | *(required)* |  |
| `name` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Overwrite` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  A name that cannot be a file name raises
  FigureTemplate:BadName; one of yours that exists raises
  FigureTemplate:Exists unless Overwrite is true. The file is
  written in the current Version.
```

</details>

##### FigureTemplate.setFolder

```matlab
setFolder(f)
```

Keep your templates in folder F ("" = the default); e.g. one the lab shares.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `f` | `(1,1) string` | *(required)* |  |

##### FigureTemplate.summary

```matlab
s = summary(fig)
```

A figure's shape in a line: "2 x 1: raster, psth; observes units".

<details><summary>Help text</summary>

```text
  With a page size of its own, across sessions or on the probe, it says so.
```

</details>

##### FigureTemplate.toStruct

```matlab
s = toStruct(t)
```

Template T as its file holds it (the current Version; the figure without its identity).
