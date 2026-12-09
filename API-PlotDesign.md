`PlotDesign` is a static class for whole looks for the analysis plots: a ground, group colors, colormaps and rules for axes, ticks, labels, legends and lines, kept as a JSON file. Default is the plots as the renderers draw them; the built-in designs (Tufte, Journal, Night, Talk, Gray panel) are in `analysis/designs`, and yours are in a designs folder of your own. The design you choose is a user preference, not part of an analysis config, so a run draws its figures in the design of whoever runs it, unless `renderFigure` is given `Design=`. The analysis app's Design menu and a script both use it. See [Plot designs](Analysis-Scripting#plot-designs).

```matlab
PlotDesign.list()                              % Default, the built-in designs, then yours
PlotDesign.use("Journal")                      % choose it: every plot on screen is redrawn
renderFigure(F, spec, fig, Design="Night")     % or pin one design to one drawing
PlotDesign.save(PlotDesign.capture(fig, Name="Mine"), "Mine");   % a drawn figure's look, kept as a design
```

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [analysis/PlotDesign.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotDesign.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [PlotDesign.PlotDesign](#plotdesignplotdesign)
  - [PlotDesign.capture](#plotdesigncapture)
  - [PlotDesign.colormap](#plotdesigncolormap)
  - [PlotDesign.current](#plotdesigncurrent)
  - [PlotDesign.currentName](#plotdesigncurrentname)
  - [PlotDesign.folder](#plotdesignfolder)
  - [PlotDesign.import](#plotdesignimport)
  - [PlotDesign.kindNames](#plotdesignkindnames)
  - [PlotDesign.list](#plotdesignlist)
  - [PlotDesign.listen](#plotdesignlisten)
  - [PlotDesign.load](#plotdesignload)
  - [PlotDesign.none](#plotdesignnone)
  - [PlotDesign.normalize](#plotdesignnormalize)
  - [PlotDesign.paint](#plotdesignpaint)
  - [PlotDesign.read](#plotdesignread)
  - [PlotDesign.redrawAll](#plotdesignredrawall)
  - [PlotDesign.remove](#plotdesignremove)
  - [PlotDesign.rulesFor](#plotdesignrulesfor)
  - [PlotDesign.save](#plotdesignsave)
  - [PlotDesign.setFolder](#plotdesignsetfolder)
  - [PlotDesign.toStruct](#plotdesigntostruct)
  - [PlotDesign.track](#plotdesigntrack)
  - [PlotDesign.use](#plotdesignuse)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Schema` | = `"ephys-plot-design"` | Constant |  |
| `Version` | = `1` | Constant |  |
| `DefaultName` | = `"Default"` | Constant |  |
| `PrefGroup` | = `"PlotDesign"` | Constant | AppPrefs: Design (the chosen name), Folder (yours) |
| `MenuTag` | = `"PlotDesignMenu"` | Constant |  |
| `ChronuxKinds` | = `["chronuxSpectrum" "chronuxSpecgram" "chronuxCoherence" "chronuxCohgram" "chronuxSpikeSpectrum" "chronuxSpikeSpecgram" " …` | Constant | The result kinds renderChronux draws (the Chronux tab): a design may keep rules for each (kindNames). |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = PlotDesign()`](#plotdesignplotdesign) | Whole looks for the analysis plots: built in, or saved by you. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`D = capture(h, opts)`](#plotdesigncapture) | The look of a drawn plot, as a design. |
| [`M = colormap(spec, n)`](#plotdesigncolormap) | N colors (N x 3) of a colormap function's name or of anchor colors (K x 3, spread evenly). |
| [`D = current()`](#plotdesigncurrent) | The design you chose, loaded. |
| [`name = currentName()`](#plotdesigncurrentname) | The name of the design you chose (DefaultName when none). |
| [`f = folder()`](#plotdesignfolder) | Your designs folder. |
| [`name = import(file, opts)`](#plotdesignimport) | Copy design FILE into your designs folder; NAME is what it is called there. |
| [`k = kindNames()`](#plotdesignkindnames) | The kinds a design's rules can be kept for (its kinds' keys): every panel |
| [`T = list()`](#plotdesignlist) | Every design: Default, the built-in ones, then yours (by name). |
| [`listen(owner, fcn)`](#plotdesignlisten) | Call FCN() whenever the chosen design or the list changes, while OWNER exists. |
| [`D = load(name)`](#plotdesignload) | The design called NAME (any case), or the design in file NAME. |
| [`D = none()`](#plotdesignnone) | The Default design: nothing changed (the renderers' own look). |
| [`D = normalize(s, where)`](#plotdesignnormalize) | A design from a struct (a decoded file); PlotDesign:Bad names WHERE. |
| [`paint(root, D)`](#plotdesignpaint) | Color the ground behind the plot drawn as ROOT with D's background. |
| [`D = read(file)`](#plotdesignread) | The design in FILE (cached until the file changes); named by the file name. |
| [`n = redrawAll()`](#plotdesignredrawall) | Redraw every plot on screen that follows the chosen design; N = how many. |
| [`remove(name)`](#plotdesignremove) | Delete your design NAME (the built-in ones stay); Default is chosen if it was. |
| [`R = rulesFor(D, kind)`](#plotdesignrulesfor) | The rules design D gives plots of KIND: the common ones, then the kind's. |
| [`file = save(D, name, opts)`](#plotdesignsave) | Write design D into your designs folder as NAME (the file NAME.json). |
| [`setFolder(f)`](#plotdesignsetfolder) | Keep your designs in folder F ("" = the default); e.g. one the lab shares. |
| [`s = toStruct(D)`](#plotdesigntostruct) | Design D as its file holds it (colors as #rrggbb). |
| [`track(target)`](#plotdesigntrack) | Redraw the figure renderFigure drew into TARGET when the design changes (enableEditing). |
| [`use(name)`](#plotdesignuse) | Choose design NAME for every plot, and redraw the plots open on screen. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `[name, description, ok] = askName(fig, name, description)` | Hidden, Static | Ask for a new design's name and description in a small modal window over FIG. |
| `f = builtinFolder()` | Hidden, Static | The built-in designs (analysis/designs). |
| `hit = cache(file, entry)` | Hidden, Static | Read designs by file: cache(FILE) looks one up, cache(FILE, ENTRY) keeps ([] drops) it. |
| `name = checkName(name)` | Hidden, Static | NAME trimmed; PlotDesign:BadName when it cannot name one of your designs. |
| `ctx = contextIn(h)` | Hidden, Static | The editing context of the plot H is part of, or of the plot drawn into H. |
| `fillMenu(menu, h)` | Hidden, Static | The Design submenu of a plot's right-click menu: every design, then save. |
| `L = listeners()` | Hidden, Static | The listen() calls whose owner still exists. |
| `t = liveTargets()` | Hidden, Static | The targets of the plots on screen (the ones renderFigure made editable). |
| `notifyChanged()` | Hidden, Static | Tell the listeners the chosen design or the list changed. |
| `saveFrom(h, name, description)` | Hidden, Static | Save the look of H's plot as one of your designs, and choose it. |
| `useFrom(h, name)` | Hidden, Static | A Design menu item: choose NAME, or say why not over H's figure. |

#### Method details

##### PlotDesign.PlotDesign

```matlab
obj = PlotDesign()
```

Whole looks for the analysis plots: built in, or saved by you.

Source: [analysis/PlotDesign.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotDesign.m)

<details><summary>Help text</summary>

```text
  A design is one look for every figure renderFigure draws: the ground the
  plot sits on, the group colors, the colormaps of images, and
  aesthetics rules (PlotAesthetics) for its components -- axes, ticks,
  axis labels, titles, legends, color bars, lines, marks and fills.
  renderFigure draws with the design you chose (a preference), then your
  rules for the plot's kind, then the plot's own rules, so the later
  win. Choosing a design redraws every plot open on screen at once.

  Designs are JSON files, named by their file name: the built-in ones
  in analysis/designs, yours in your designs folder (folder). Default
  is no file: the plots as the renderers draw them.

  Choosing
    T = PlotDesign.list()            Name, Description, Source ("built-in" | "mine"), File
    n = PlotDesign.currentName()     the design chosen (DefaultName when none)
    D = PlotDesign.current()         ... loaded (Default when it cannot be read)
    PlotDesign.use(NAME)             choose it; every open plot is redrawn
    D = PlotDesign.load(NAME)        a design by name, or from a file
  Making
    D = PlotDesign.capture(H)        the look of the plot H is part of, as a design
    f = PlotDesign.save(D, NAME)     into your designs folder (Overwrite=true to replace)
    PlotDesign.remove(NAME)          delete one of yours
    n = PlotDesign.import(FILE)      copy a design file into your folder
    f = PlotDesign.folder()          your designs folder; PlotDesign.setFolder(F)
  Drawing (renderFigure)
    R = PlotDesign.rulesFor(D, KIND) the rules D gives plots of KIND
    PlotDesign.paint(ROOT, D)        the ground behind the plot drawn as ROOT
    M = PlotDesign.colormap(SPEC, N) N colors of a colormap name or anchor colors
    PlotDesign.listen(OWNER, FCN)    FCN() after the chosen design changes

  File fields (all optional):
    name, description
    background  the ground behind the plot ("" = as drawn)
    palette     the colors of the groups, in order
    single      the color of a plot with one group
    sequential  the colors of ordered groups (a numeric parameter with
                more than two values) and an evoked butterfly's depths
    heat        images: heat map, probe map
    diverging   signed images: correlation map, auROC heat map
    rules       PlotAesthetics rules (role, group, property, value; no panel) for
                every plot
    kinds       rules for one panel type (or "figure", or a Chronux
                kind: kindNames), drawn after the common ones:
                {"heatmap": [...], "corrmap": [...]}; a key that is
                none of them (a retired plot kind) is dropped with a
                warning (PlotDesign:UnknownKind)
  A color is a name, #rrggbb or [r g b]; a colormap is the name of a
  colormap function or a list of colors, spread evenly from the
  lowest value to the highest. A FontName may list fallbacks
  ("Palatino Linotype, Georgia"): the first one installed is used. A
  plot's own Style settings choose the colors only when its group
  colors are "lines" and its heat colors "auto".

  See also PlotAesthetics, renderFigure, PlotAestheticsDialog.
```

</details>

##### PlotDesign.capture

```matlab
D = capture(h, opts)
```

The look of a drawn plot, as a design.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `h` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Base` |  | `[]` |  |
| `Name` | `(1,1) string` | `""` |  |
| `Description` | `(1,1) string` | `""` |  |
| `Spec` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  D = PlotDesign.capture(H) takes the plot H belongs to (a
  component of it, or the target renderFigure drew into) and reads
  every property the aesthetics editor offers, for every
  component: a value all the components of a role share becomes
  a rule for that role (every group). The colors the groups are
  drawn in become the palette (or, for ordered groups, the
  sequential colors; one group: single), the ground becomes the
  background and an image's colormap its heat or diverging
  colors. A color that differs from group to group belongs to
  the palette, not a rule. What the plot does not show comes from
  Base (default: the design it was drawn with). The rules are
  kept for every plot, except those read from a heat map, probe
  map, correlation map or spectrogram, whose axes are drawn
  their own way (a colored map): those are kept for that panel
  type only (kinds). Each tile's panel type is looked up by the
  panel id it is tagged with, in Spec when given (a figure
  spec: Config.figureFor), else in the editing context
  renderFigure keeps for the panels it drew (panelTypes), so a
  figure's map panels give rules for their types and its other
  panels the common rules.

  Options: Base (a design or a name), Name, Description, Spec.
```

</details>

##### PlotDesign.colormap

```matlab
M = colormap(spec, n)
```

N colors (N x 3) of a colormap function's name or of anchor colors (K x 3, spread evenly).

##### PlotDesign.current

```matlab
D = current()
```

The design you chose, loaded.

<details><summary>Help text</summary>

```text
  One that cannot be read gives Default and the warning
  PlotDesign:Unusable (once per name and reason).
```

</details>

##### PlotDesign.currentName

```matlab
name = currentName()
```

The name of the design you chose (DefaultName when none).

##### PlotDesign.folder

```matlab
f = folder()
```

Your designs folder.

<details><summary>Help text</summary>

```text
  Your choice (setFolder), else EphysPlotDesigns beside MATLAB's
  preferences folder (the same for every MATLAB release). With
  the apps' preferences in a file (AppPrefs.useTemporary: tests),
  a folder beside that file.
```

</details>

##### PlotDesign.import

```matlab
name = import(file, opts)
```

Copy design FILE into your designs folder; NAME is what it is called there.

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
```

</details>

##### PlotDesign.kindNames

```matlab
k = kindNames()
```

The kinds a design's rules can be kept for (its kinds' keys): every panel

<details><summary>Help text</summary>

```text
  type (EphysAnalysisConfig.panelTypes), "figure" (a figure's own rules) and the
  Chronux tab's result kinds (renderChronux).
```

</details>

##### PlotDesign.list

```matlab
T = list()
```

Every design: Default, the built-in ones, then yours (by name).

<details><summary>Help text</summary>

```text
  A file of yours named like a built-in design is left out; one
  that cannot be read is listed with the reason as its
  description.
```

</details>

##### PlotDesign.listen

```matlab
listen(owner, fcn)
```

Call FCN() whenever the chosen design or the list changes, while OWNER exists.

##### PlotDesign.load

```matlab
D = load(name)
```

The design called NAME (any case), or the design in file NAME.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

##### PlotDesign.none

```matlab
D = none()
```

The Default design: nothing changed (the renderers' own look).

##### PlotDesign.normalize

```matlab
D = normalize(s, where)
```

A design from a struct (a decoded file); PlotDesign:Bad names WHERE.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `s` |  | *(required)* |  |
| `where` | `(1,1) string` | `"design"` |  |

##### PlotDesign.paint

```matlab
paint(root, D)
```

Color the ground behind the plot drawn as ROOT with D's background.

<details><summary>Help text</summary>

```text
  The ground is the figure, panel, tab or grid the plot's layout
  sits in, or that renderFigure laid its axes out on (a plot
  drawn into an axes has none). Its color before
  the first design is remembered and comes back with a design
  that has no background.
```

</details>

##### PlotDesign.read

```matlab
D = read(file)
```

The design in FILE (cached until the file changes); named by the file name.

##### PlotDesign.redrawAll

```matlab
n = redrawAll()
```

Redraw every plot on screen that follows the chosen design; N = how many.

##### PlotDesign.remove

```matlab
remove(name)
```

Delete your design NAME (the built-in ones stay); Default is chosen if it was.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

##### PlotDesign.rulesFor

```matlab
R = rulesFor(D, kind)
```

The rules design D gives plots of KIND: the common ones, then the kind's.

<details><summary>Help text</summary>

```text
  Normalized (PlotAesthetics.normalizeRules), so a design made
  by hand joins the user's and a plot's own rules whatever
  fields its rules were given with.
```

</details>

##### PlotDesign.save

```matlab
file = save(D, name, opts)
```

Write design D into your designs folder as NAME (the file NAME.json).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `D` | `(1,1) struct` | *(required)* |  |
| `name` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Overwrite` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  A name of a built-in design, or one that cannot be a file
  name, raises PlotDesign:BadName; one of yours that exists
  raises PlotDesign:Exists unless Overwrite is true.
```

</details>

##### PlotDesign.setFolder

```matlab
setFolder(f)
```

Keep your designs in folder F ("" = the default); e.g. one the lab shares.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `f` | `(1,1) string` | *(required)* |  |

##### PlotDesign.toStruct

```matlab
s = toStruct(D)
```

Design D as its file holds it (colors as #rrggbb).

##### PlotDesign.track

```matlab
track(target)
```

Redraw the figure renderFigure drew into TARGET when the design changes (enableEditing).

##### PlotDesign.use

```matlab
use(name)
```

Choose design NAME for every plot, and redraw the plots open on screen.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Raises PlotDesign:Unknown or PlotDesign:Bad when it cannot be
  read (and nothing changes).
```

</details>
