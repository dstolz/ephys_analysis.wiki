`PlotConsole` is the analysis app's figures from the command line: every [EphysFigGenApp](API-EphysFigGenApp) has one, `app.Plots`, a tree of figures, panels, parts and their properties (`PlotFigureNode`, `PlotPanelNode`, `PlotPartNode`). Each change you type is one step of the app's undo history, the preview follows, and Save, runs, reports and generated scripts take it like any other edit. The [command-line guide](Analysis-App-Command-Line) shows how to start.

Source: [analysis/PlotConsole.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotConsole.m).

## Reference

<!-- toc -->
**Contents**

- [PlotConsole](#plotconsole)
  - [Properties](#properties)
  - [Constructor](#constructor)
  - [Public methods](#public-methods)
  - [Non-public methods](#non-public-methods)
  - [Method details](#method-details)
- [PlotFigureNode](#plotfigurenode)
  - [Properties](#properties-1)
  - [Constructor](#constructor-1)
  - [Public methods](#public-methods-1)
  - [Non-public methods](#non-public-methods-1)
  - [Method details](#method-details-1)
- [PlotPanelNode](#plotpanelnode)
  - [Properties](#properties-2)
  - [Constructor](#constructor-2)
  - [Public methods](#public-methods-2)
  - [Non-public methods](#non-public-methods-2)
  - [Method details](#method-details-2)
- [PlotPartNode](#plotpartnode)
  - [Properties](#properties-3)
  - [Constructor](#constructor-3)
  - [Public methods](#public-methods-3)
  - [Non-public methods](#non-public-methods-3)
  - [Method details](#method-details-3)
- [PlotNode](#plotnode)
  - [Properties](#properties-4)
  - [Constructor](#constructor-4)
  - [Public methods](#public-methods-4)
  - [Non-public methods](#non-public-methods-4)
  - [Method details](#method-details-4)

<!-- /toc -->

### PlotConsole

**Kind:** handle class (inherits `PlotNode`) &nbsp;·&nbsp; **Source:** [analysis/PlotConsole.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotConsole.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Immediate` | `(1,1) matlab.lang.OnOffSwitchState` = `matlab.lang.OnOffSwitchState.on` |  | on (default): each change is made at once; off: kept for apply |
| `Pending` |  | Dependent, SetAccess=private | the changes kept while Immediate is off: a table, Figure, Panel, Change |
| `Figures` |  | Dependent, SetAccess=private | the figures' ids, in the app's order (a string row) |
| `App` | = `[]` | SetAccess=private, Hidden | the EphysFigGenApp |
| `Queue` | = `repmat(struct('kind', "", 'figure', "", 'panel', "", 'role', "", 'group', "", 'property', "", 'path', "", 'value', [], ' …` | SetAccess=private, Hidden |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = PlotConsole(app)`](#plotconsoleplotconsole) | An analysis app's figures from the command line: figures, panels, parts and their properties as a tree of objects. |

#### Public methods

| Method | Description |
| --- | --- |
| [`obj = apply(obj)`](#plotconsoleapply) | Make the changes kept while Immediate is off: one step of the app's undo history, one redraw. |
| [`obj = discard(obj)`](#plotconsolediscard) | Drop the changes kept while Immediate is off; the app has none of them. |
| [`disp(obj)`](#plotconsoledisp) | The figures, and what can be typed next. |
| [`f = Figure(obj, id)`](#plotconsolefigure) | A figure of the app: Figure("id"), Figure(k) by its place in the list, Figure() the one shown. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `change(obj, ops)` | ?PlotNode | Make the changes OPS (newOp): at once when Immediate is on, else kept for apply. |
| `changeSetting(obj, figureId, panelId, notSettings, rest, value)` | ?PlotNode | node.Settings&lt;REST&gt; = VALUE: one setting of figure FIGUREID (PANELID "") or of its panel PANELID. |
| `commit(obj, cfg, ops)` | private | Give the app CFG, the config with the changes OPS made, as one step of its undo history. |
| `names = dotMethods(~)` | protected |  |
| `[v, usedArgs] = dotOther(obj, name, args, called)` | protected |  |
| `names = dotProperties(~)` | protected |  |
| `names = dotSettable(~)` | protected |  |
| `[T, look] = drawnParts(obj, figureId, panelId)` | ?PlotNode | The parts the app's preview of figure FIGUREID holds, those of panel PANELID ("" = all): PlotAesthetics.components' rows with a role. |
| `[fig, k, id] = figureAt(obj, id)` | ?PlotNode | The figure ID names now, as it will be with the changes kept: its struct, index and id (PlotConsole:Gone when it is gone). |
| `op = newOp(kind, figure, o)` | ?PlotNode, Static | One change: KIND "look" (a rule), "forget" (rules dropped) or "setting" (a config value at PATH). |
| `app = openApp(obj)` | ?PlotNode | The app, while its window is open (PlotConsole:Closed otherwise). |
| `[panel, j, fig, k] = panelAt(obj, figureId, panelId)` | ?PlotNode | Panel PANELID of the figure FIGUREID names now, with the changes kept (PlotConsole:Gone when it is gone). |
| `[cfg, made] = replay(obj, cfg, ops, strict, quiet)` | private | CFG with the changes OPS made on its figures; MADE are those made. |

#### Method details

##### PlotConsole.PlotConsole

```matlab
obj = PlotConsole(app)
```

An analysis app's figures from the command line: figures, panels, parts and their properties as a tree of objects.

Source: [analysis/PlotConsole.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotConsole.m)

<details><summary>Help text</summary>

```text
  Every EphysFigGenApp has one, app.Plots. It changes what the
  Figures tab's editor and the right-click aesthetics editor change,
  by typing: each change goes into the app's config as one step of
  its undo history, the preview follows, and Save, runs, reports and
  generated scripts take it like any other edit.

    app = EphysFigGenApp.current();     % the app open now (or keep the handle: app = EphysFigGenApp(...))
    p = app.Plots;

  The tree
    p                                   the console: typed alone, it lists the figures
    p.Figure("unit_card")               a figure, by id or by number (PlotFigureNode); p.Figure() is the one shown
      .Panel("psth_1")                  a panel of it, by id or by number (PlotPanelNode)
        .rateFill                       a part drawn in it, by its role (PlotPartNode): .axes, .xlabel, .sem, ...
          ("Go")                        ... of one group only: a trial group, a series, a channel
            .FaceColor                  a property of the part
  A part named on a figure, p.Figure("unit_card").xlabel, is that
  part in every panel. Each object typed alone says what it holds
  and what can follow it; Parts, Looks and Properties list it as a
  table. Parts names what a figure draws: a PSTH drawn as filled bars
  (a new one) draws rateFill, one drawn as a line (or as unfilled
  bars) rate; a raster's axes are rasterAxes, the other panels' axes.

  Changing the look of a part
    f = p.Figure("unit_card");
    f.Panel("psth_1").rateFill.FaceColor = "red";  % the fill of the PSTH's bars: a name, "#1f77b4", or [r g b]
    f.Panel("psth_1").rateFill("Go").FaceAlpha = 0.4;   % one trial group's
    f.Panel("psth_1").rate.LineWidth = 2;          % the PSTH's line, when it is drawn as one
    f.Panel("raster_1").rasterAxes.Box = "off";    % a raster's axes
    f.xlabel.FontSize = 11;                        % every panel's x label
    f.legend.FontSize = 8;
    f.Panel("psth_1").sem.set(FaceAlpha=0.2, EdgeColor="none");   % several at once (the error band)
    f.Panel("psth_1").rateFill.FaceColor = [];     % forget it: as the design draws it
  Each is remembered with the figure as a look (a PlotAesthetics
  rule in its aesthetics, for the panel named), as the aesthetics
  editor's "Remember for this figure" does.

  Changing a setting (what the Figures tab's editor shows; the names
  are the config's: documentation/EphysAnalysisConfig.md)
    f.Settings.title = "Unit {unit}";
    f.Settings.style.FontSize = 9;
    f.Panel("psth_1").Settings.yLabel = "Rate (sp/s)";
    f.Panel("psth_1").Settings.options.histStyle = "line";

  At once, or together: one switch
    p.Immediate = true     (the default) each change is made as it is
                           typed: one undo step, the preview follows
    p.Immediate = false    the changes are kept (p.Pending lists them)
                           and nothing changes in the app until
      p.apply()            makes them all: one undo step, one redraw
      p.discard()          or drops them
    Turning Immediate on again makes the changes kept. While changes
    are kept, what is read (a property, Settings, Looks) is the
    figure as it will be with them.

  What follows a change in the app: a look alone redraws the figure
  shown from the result its preview holds, nothing computed, when
  that drawing was current; any other change follows the Auto slider
  as an edit in the editor does. A figure not shown is marked out of
  date in the tree; p.Figure(id).show() shows and draws it. Edit >
  Undo takes a change back.

  Errors: PlotConsole:Closed (the app's window is closed),
  PlotConsole:NoFigure, PlotConsole:NoPanel, PlotConsole:NoPart,
  PlotConsole:NoProperty, PlotConsole:NoSetting, PlotConsole:Gone (a
  figure or panel kept in a variable is no longer there),
  PlotConsole:ReadOnly, PlotConsole:Invalid (a setting the config's
  validate refuses), PlotAesthetics:BadValue (a value the property
  does not take). Warnings: PlotConsole:NotDrawn (the preview drawn
  shows no such part: the look is kept all the same),
  PlotConsole:Skipped (a kept change whose figure or panel is gone),
  PlotConsole:Check (a new warning of the config's validate).

  See also EphysFigGenApp, PlotFigureNode, PlotPanelNode, PlotPartNode, PlotAesthetics, EphysAnalysisConfig.

Constructor:
  The console of APP (EphysFigGenApp makes its own: app.Plots).
```

</details>

##### PlotConsole.apply

```matlab
obj = apply(obj)
```

Make the changes kept while Immediate is off: one step of the app's undo history, one redraw.

<details><summary>Help text</summary>

```text
  The changes are made on the app's config as it is now, so
  an edit made in the window meanwhile is kept. A change
  whose figure or panel is gone is left out, with the warning
  PlotConsole:Skipped.
```

</details>

##### PlotConsole.discard

```matlab
obj = discard(obj)
```

Drop the changes kept while Immediate is off; the app has none of them.

##### PlotConsole.disp

```matlab
disp(obj)
```

The figures, and what can be typed next.

##### PlotConsole.Figure

```matlab
f = Figure(obj, id)
```

A figure of the app: Figure("id"), Figure(k) by its place in the list, Figure() the one shown.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `id` |  | `[]` |  |

### PlotFigureNode

**Kind:** handle class (inherits `PlotNode`) &nbsp;·&nbsp; **Source:** [analysis/PlotFigureNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotFigureNode.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Id` |  | Dependent, SetAccess=private | the figure's id, now |
| `Index` |  | Dependent, SetAccess=private | its place in the app's list of figures |
| `Panels` |  | Dependent, SetAccess=private | its panels' ids (a string row) |
| `Parts` |  | Dependent, SetAccess=private | what the app's preview of it draws: a table (no rows until it is previewed) |
| `Looks` |  | Dependent, SetAccess=private | the looks remembered with it: a table |
| `Settings` |  | Dependent, SetAccess=private | its settings, as the config holds them (a struct); set one with f.Settings.&lt;name&gt; = value |
| `NotSettings` | = `["id" "autoId" "panels" "aesthetics"]` | Constant, Hidden | a figure's fields Settings leaves out: set by the app, through Panel(...) and through the parts |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = PlotFigureNode(console, id)`](#plotfigurenodeplotfigurenode) | One figure of an analysis app, from the command line: its panels, parts, looks and settings. |

#### Public methods

| Method | Description |
| --- | --- |
| [`disp(obj)`](#plotfigurenodedisp) | The figure's panels, parts and looks, and what can be typed next. |
| [`obj = forget(obj)`](#plotfigurenodeforget) | Forget every look remembered with the figure, its panels' too (as the editor's Forget). |
| [`p = Panel(obj, id)`](#plotfigurenodepanel) | A panel of the figure: Panel("id"), or Panel(k) by its place in the figure's list of panels. |
| [`p = Part(obj, role, group)`](#plotfigurenodepart) | A part of the figure by its role, in every panel: Part("xlabel"), the same as f.xlabel; Part("rateFill", "Go") one group of it. |
| [`obj = show(obj)`](#plotfigurenodeshow) | Show the figure on the app's Figures tab, and draw its preview when that is not current (the Preview button). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `done = assign(obj, name, rest, value)` | protected | f.Settings.&lt;path&gt; = VALUE: one setting of the figure; the rest as any node. |
| `names = dotMethods(~)` | protected |  |
| `[v, usedArgs] = dotOther(obj, name, args, called)` | protected | f.&lt;role&gt;: that part in every panel; f.&lt;role&gt;("group") one group of it. |
| `names = dotProperties(~)` | protected |  |
| `s = nodeWord(obj)` | protected |  |

#### Method details

##### PlotFigureNode.PlotFigureNode

```matlab
obj = PlotFigureNode(console, id)
```

One figure of an analysis app, from the command line: its panels, parts, looks and settings.

Source: [analysis/PlotFigureNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotFigureNode.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `console` | `(1,1) PlotConsole` | *(required)* |  |
| `id` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  f = app.Plots.Figure("unit_card") (PlotConsole.Figure: by id, by
  number, or none for the figure shown). Typed alone, f says what it
  holds.

    f.Panel("psth_1")       a panel, by id or by number (PlotPanelNode)
    f.xlabel                a part of the figure, by its role
                            (PlotPartNode): that part in every panel,
                            or the figure's own (plotTitle, a legend
                            outside the panels). f.Part("xlabel") is
                            the same; f.rateFill("Go") one group of it
    f.xlabel.FontSize = 11  a look, remembered with the figure
    f.Settings              the figure's settings, as the config
                            holds them (title, style, size, observe,
                            ref, window, selection, sessions, probe,
                            latency, layout, enabled); one is set
                            with f.Settings.style.FontSize = 9
    f.Panels                its panels' ids
    f.Parts                 what the app's preview of it draws: a
                            table Panel, Part, Group, Type, Label
                            (no rows until it is previewed)
    f.Looks                 the looks remembered with it: a table
                            Panel, Part, Group, Property, Value
    f.forget()              forget them all (as the editor's Forget)
    f.show()                show it on the Figures tab and draw its
                            preview when that is not current
    f.Id, f.Index           its id and its place in the list, now

  The figure is found by its id each time, following a rename (an
  automatic id that followed an edit); once it is removed, using f
  raises PlotConsole:Gone. The id, the panels and the looks are not
  set through Settings (PlotConsole:NoSetting): looks through the
  parts, panels in the Figures tab.

  See also PlotConsole, PlotPanelNode, PlotPartNode, EphysAnalysisConfig.

Constructor:
  The figure ID of CONSOLE's app (PlotConsole.Figure makes it).
```

</details>

##### PlotFigureNode.disp

```matlab
disp(obj)
```

The figure's panels, parts and looks, and what can be typed next.

##### PlotFigureNode.forget

```matlab
obj = forget(obj)
```

Forget every look remembered with the figure, its panels' too (as the editor's Forget).

##### PlotFigureNode.Panel

```matlab
p = Panel(obj, id)
```

A panel of the figure: Panel("id"), or Panel(k) by its place in the figure's list of panels.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `id` |  | *(required)* |  |

##### PlotFigureNode.Part

```matlab
p = Part(obj, role, group)
```

A part of the figure by its role, in every panel: Part("xlabel"), the same as f.xlabel; Part("rateFill", "Go") one group of it.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `role` | `(1,1) string` | *(required)* |  |
| `group` | `(1,1) string` | `""` |  |

##### PlotFigureNode.show

```matlab
obj = show(obj)
```

Show the figure on the app's Figures tab, and draw its preview when that is not current (the Preview button).

### PlotPanelNode

**Kind:** handle class (inherits `PlotNode`) &nbsp;·&nbsp; **Source:** [analysis/PlotPanelNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotPanelNode.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Id` |  | Dependent, SetAccess=private | the panel's id |
| `Type` |  | Dependent, SetAccess=private | its type ("psth", "raster", ...) |
| `Index` |  | Dependent, SetAccess=private | its place among the figure's panels |
| `Parts` |  | Dependent, SetAccess=private | what the app's preview draws in it: a table (no rows until the figure is previewed) |
| `Looks` |  | Dependent, SetAccess=private | the looks remembered for this panel: a table |
| `Settings` |  | Dependent, SetAccess=private | its settings, as the config holds them (a struct); set one with pn.Settings.&lt;name&gt; = value |
| `NotSettings` | = `["id" "type"]` | Constant, Hidden | a panel's fields Settings leaves out |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = PlotPanelNode(console, figureId, panelId)`](#plotpanelnodeplotpanelnode) | One panel of an analysis app's figure, from the command line: its parts, looks and settings. |

#### Public methods

| Method | Description |
| --- | --- |
| [`disp(obj)`](#plotpanelnodedisp) | The panel's parts and looks, and what can be typed next. |
| [`obj = forget(obj)`](#plotpanelnodeforget) | Forget the looks remembered for this panel (the figure's own, for every panel, stay). |
| [`p = Part(obj, role, group)`](#plotpanelnodepart) | A part drawn in the panel, by its role: Part("rateFill"), the same as pn.rateFill; Part("rateFill", "Go") one group of it. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `done = assign(obj, name, rest, value)` | protected | pn.Settings.&lt;path&gt; = VALUE: one setting of the panel; the rest as any node. |
| `names = dotMethods(~)` | protected |  |
| `[v, usedArgs] = dotOther(obj, name, args, called)` | protected | pn.&lt;role&gt;: that part of the panel; pn.&lt;role&gt;("group") one group of it. |
| `names = dotProperties(~)` | protected |  |
| `s = nodeWord(obj)` | protected |  |

#### Method details

##### PlotPanelNode.PlotPanelNode

```matlab
obj = PlotPanelNode(console, figureId, panelId)
```

One panel of an analysis app's figure, from the command line: its parts, looks and settings.

Source: [analysis/PlotPanelNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotPanelNode.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `console` | `(1,1) PlotConsole` | *(required)* |  |
| `figureId` | `(1,1) string` | *(required)* |  |
| `panelId` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  pn = app.Plots.Figure("unit_card").Panel("psth_1")
  (PlotFigureNode.Panel: by id or by number). Typed alone, pn says
  what it holds.

    pn.rateFill              a part drawn in the panel, by its role
                             (PlotPartNode): .axes (a raster's:
                             .rasterAxes), .xlabel, .ylabel,
                             .tileTitle, .sem, .zeroLine, ...;
                             pn.Part("rateFill") is the same, and
                             pn.rateFill("Go") one group of it
    pn.rateFill.FaceColor = "red"
                             a look of this panel alone, remembered
                             with the figure
    pn.Settings              the panel's settings, as the config
                             holds them (title, xLabel, yLabel,
                             xSide, ySide, xShow, yShow, box, rect,
                             ref, window, selection, layers, options,
                             note, overlays); one is set with
                             pn.Settings.options.yLim = [0 50]
    pn.Parts                 what the app's preview draws in it: a
                             table Panel, Part, Group, Type, Label
    pn.Looks                 the looks remembered for this panel
    pn.forget()              forget them
    pn.Id, pn.Type, pn.Index its id, its type and its place among
                             the figure's panels, now

  The panel is found by its figure's id and its own each time; once
  it is removed, using pn raises PlotConsole:Gone. Its id and type
  are not set here (PlotConsole:NoSetting): a type change resets the
  type's options, which the Figures tab does.

  See also PlotConsole, PlotFigureNode, PlotPartNode, EphysAnalysisConfig.

Constructor:
  Panel PANELID of figure FIGUREID of CONSOLE's app (PlotFigureNode.Panel makes it).
```

</details>

##### PlotPanelNode.disp

```matlab
disp(obj)
```

The panel's parts and looks, and what can be typed next.

##### PlotPanelNode.forget

```matlab
obj = forget(obj)
```

Forget the looks remembered for this panel (the figure's own, for every panel, stay).

##### PlotPanelNode.Part

```matlab
p = Part(obj, role, group)
```

A part drawn in the panel, by its role: Part("rateFill"), the same as pn.rateFill; Part("rateFill", "Go") one group of it.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `role` | `(1,1) string` | *(required)* |  |
| `group` | `(1,1) string` | `""` |  |

### PlotPartNode

**Kind:** handle class (inherits `PlotNode`) &nbsp;·&nbsp; **Source:** [analysis/PlotPartNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotPartNode.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Role` |  | Dependent, SetAccess=private | the part's role (PlotAesthetics.roles) |
| `Label` |  | Dependent, SetAccess=private | the role's name for people ("PSTH", "Error band") |
| `Group` |  | Dependent, SetAccess=private | the group it is narrowed to ("" = every group) |
| `Panel` |  | Dependent, SetAccess=private | the panel it is in ("" = every panel of the figure) |
| `Figure` |  | Dependent, SetAccess=private | its figure's id, now |
| `Groups` |  | Dependent, SetAccess=private | the groups of it the app's preview draws (a string row) |
| `Properties` |  | Dependent, SetAccess=private | its properties: a table Property, Label, Takes, Drawn, Remembered |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = PlotPartNode(console, figureId, panelId, role, group)`](#plotpartnodeplotpartnode) | One part of an analysis app's figure, from the command line: its properties read and set. |

#### Public methods

| Method | Description |
| --- | --- |
| [`disp(obj)`](#plotpartnodedisp) | Where the part is, its groups and its properties, and what can be typed next. |
| [`obj = forget(obj, varargin)`](#plotpartnodeforget) | Forget what is remembered for the part: forget() every property, forget("Color", "LineWidth") those. |
| [`v = get(obj, name)`](#plotpartnodeget) | The value of property NAME: as remembered for this part, else as the app's preview draws it. |
| [`obj = set(obj, varargin)`](#plotpartnodeset) | Set properties of the part: set("Color", "red", "LineWidth", 2) or set(Color="red", LineWidth=2), as one change. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `done = assign(obj, name, rest, value)` | protected | pt.&lt;Property&gt; = VALUE: set it (set); the node's own names as any node. |
| `[p, usedArgs] = byRole(console, figureId, panelId, name, args, called)` | ?PlotNode, Static | node.&lt;name&gt; on a figure or panel: the part of that role; node.&lt;name&gt;("group") one group of it. |
| `names = dotMethods(~)` | protected |  |
| `[v, usedArgs] = dotOther(obj, name, ~, ~)` | protected | pt.&lt;Property&gt;: its value (get). |
| `names = dotProperties(~)` | protected |  |
| `op = forgetOp(obj, name)` | private | The change that forgets what is remembered for property NAME of the part ("": every property). |
| `H = handlesOf(obj)` | private | The part's objects in the app's preview: H.h (a row), each one's H.panel and H.group; H.drawing says whether the figure has a drawing at all, H.roles the roles it draws where the part is. |
| `op = lookOp(obj, P, name, value)` | private | The change that sets property NAME of the part to VALUE (checked: PlotAesthetics.typedValue), or forgets it (VALUE [] or missing). |
| `L = looksTable(R)` | ?PlotNode, Static | Rules as a node's Looks shows them: Panel, Part, Group, Property, Value. |
| `s = nodeWord(obj)` | protected |  |
| `v = parenGet(obj, args)` | protected | pt("group"): the part narrowed to that group. |
| `P = partsTable(T)` | ?PlotNode, Static | drawnParts' rows as a node's Parts shows them: Panel, Part, Group, Type, Label. |
| `s = pathText(obj)` | private | The part as it is typed, for a change's line: psth_1.rateFill("Go"). |
| `printParts(T, look, what, var)` | ?PlotNode, Static | A node's disp: the roles drawn in it (T: drawnParts' rows), or why none is listed. |
| `[P, H] = propertiesOf(obj)` | private | The properties the part takes (PlotAesthetics.editableProperties' entries) and its objects drawn, H. |
| `name = propertyNamed(obj, P, name)` | private | NAME as one of the part's properties P is spelled (whatever the case); PlotConsole:NoProperty when it has none. |
| `[has, v] = remembered(obj, R, name)` | private | The value the looks R (rulesOf) give the whole part for property NAME: the last rule that reaches it, when that rule covers it. |
| `R = rulesOf(obj)` | private | The figure's looks with the changes kept, those of this part's role. |
| `s = shortText(v, plain, look)` | ?PlotNode, Static | A value in a few characters, for a table or a message: text quoted, numbers as typed, a struct by its size. |
| `warnNotDrawn(obj, H)` | private | Say so when the figure has a drawing and it shows no object of this part (PlotConsole:NotDrawn): the look is kept all the same. |
| `s = whatText(obj)` | private | The part in words, for a message: the PSTH (rate) of panel "psth_1", group "Go". |
| `s = whereText(obj, fig)` | private | disp's first line: the part, its panel (or every panel), its figure, its group (or every group). |

#### Method details

##### PlotPartNode.PlotPartNode

```matlab
obj = PlotPartNode(console, figureId, panelId, role, group)
```

One part of an analysis app's figure, from the command line: its properties read and set.

Source: [analysis/PlotPartNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotPartNode.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `console` | `(1,1) PlotConsole` | *(required)* |  |
| `figureId` | `(1,1) string` | *(required)* |  |
| `panelId` | `(1,1) string` | *(required)* |  |
| `role` | `(1,1) string` | *(required)* |  |
| `group` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  A part is what the aesthetics editor calls a component: everything
  a figure draws with one role -- the fill of a PSTH's bars
  (rateFill: a new PSTH is filled bars), its line when it is drawn as
  a line or as unfilled bars (rate), its error
  band (sem), the raster's ticks (rasterTicks), a panel's axes (a
  raster's: rasterAxes), its
  x and y label (xlabel, ylabel) and title (tileTitle), the legend,
  the figure's title (plotTitle), ...: PlotAesthetics.roles() lists
  the roles. It is reached through a figure or a panel:

    pn = app.Plots.Figure("unit_card").Panel("psth_1");
    pt = pn.rateFill;             % the fill of that panel's PSTH bars (pn.Part("rateFill") is the same)
    pt = pn.rateFill("Go");       % ... of the trial group "Go" only
    pt = app.Plots.Figure("unit_card").xlabel;   % every panel's x label

  Typed alone, pt lists its properties: what each takes, its value
  as the preview draws it and the value remembered.

    pt.FaceColor                  read one: as remembered, else as drawn
    pt.FaceColor = "red";         set one: a color is a name, "#1f77b4" or [r g b]
    pt.LineStyle = "dashed";      a choice by its word or its symbol ("--")
    pt.Visible = false;           on / off as true / false or "on" / "off"
    pt.set(FaceColor="red", FaceAlpha=0.4);   several, as one change
    pt.get("FaceColor")           the same as pt.FaceColor
    pt.FaceColor = [];            forget one: drawn as the design has it again
    pt.forget()                   forget them all; pt.forget("FaceColor", "FaceAlpha") those
    pt("Go")                      the part narrowed to one group
    pt.Properties                 the list as a table
    pt.Groups                     the groups of it the preview draws
    pt.Role, pt.Label, pt.Group, pt.Panel, pt.Figure   where it is

  A property set is remembered with the figure as a look: a
  PlotAesthetics rule (role, group, property, value) in the figure's
  aesthetics, naming the panel when the part was reached through one,
  exactly as the aesthetics editor's "Remember for this figure"
  keeps it. So it is saved with the config, drawn by runs, reports
  and generated scripts, listed by the figure's Looks, and undone by
  Edit > Undo. A later, wider change wins over an earlier, narrower
  one (PlotAesthetics.mergeRules): the x label of every panel set
  after one panel's replaces that panel's.

  A value is checked as it is typed (PlotAesthetics.typedValue,
  strict: PlotAesthetics:BadValue); a property the part's objects do
  not have, PlotConsole:NoProperty. A part the preview does not draw
  can be set all the same, with the warning PlotConsole:NotDrawn:
  the look shows once the figure draws that part.

  See also PlotConsole, PlotFigureNode, PlotPanelNode, PlotAesthetics, PlotAestheticsDialog.

Constructor:
  The part ROLE (group GROUP; "" = every group) of figure FIGUREID, in its panel PANELID ("" = every panel).
```

</details>

##### PlotPartNode.disp

```matlab
disp(obj)
```

Where the part is, its groups and its properties, and what can be typed next.

##### PlotPartNode.forget

```matlab
obj = forget(obj, varargin)
```

Forget what is remembered for the part: forget() every property, forget("Color", "LineWidth") those.

<details><summary>Help text</summary>

```text
  Only the looks of this part as it was reached: a part of
  one panel, that panel's; of one group, that group's. A part
  of the whole figure forgets its panels' too.
```

</details>

##### PlotPartNode.get

```matlab
v = get(obj, name)
```

The value of property NAME: as remembered for this part, else as the app's preview draws it.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

<details><summary>Help text</summary>

```text
  The value remembered is the one the looks give the whole
  part (the last rule that reaches it, when that rule covers
  it: the changes kept while Immediate is off count). Without
  one, the value drawn: one value when every object of the
  part has it, else a table Panel, Group, Value of those
  drawn. missing when nothing is remembered and the figure
  has no drawing kept.
```

</details>

##### PlotPartNode.set

```matlab
obj = set(obj, varargin)
```

Set properties of the part: set("Color", "red", "LineWidth", 2) or set(Color="red", LineWidth=2), as one change.

<details><summary>Help text</summary>

```text
  A value [] (or missing) forgets what is remembered for
  that property. The change is made at once, or kept while
  the console's Immediate is off (PlotConsole.apply).
```

</details>

### PlotNode

**Kind:** abstract handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/PlotNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotNode.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Console` | = `[]` | SetAccess=protected, Hidden | the PlotConsole at the root (the console: itself) |
| `FigureId` | `(1,1) string` = `""` | SetAccess=protected, Hidden | the node's figure: its id when the node was made (followed through its renames: PlotConsole.figureAt) |
| `PanelId` | `(1,1) string` = `""` | SetAccess=protected, Hidden | its panel's id ("" = the whole figure) |
| `RoleName` | `(1,1) string` = `""` | SetAccess=protected, Hidden | a part's role (PlotAesthetics.roles) |
| `GroupName` | `(1,1) string` = `""` | SetAccess=protected, Hidden | a part's group ("" = every group) |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = PlotNode(console, figureId, panelId, role, group)`](#plotnodeplotnode) | One object of the command line's tree of an analysis app's figures: the syntax they share. |

#### Public methods

| Method | Description |
| --- | --- |
| [`n = numArgumentsFromSubscript(~, ~, ~)`](#plotnodenumargumentsfromsubscript) | A path gives one value, and takes one. |
| [`obj = subsasgn(obj, S, value)`](#plotnodesubsasgn) | obj.Path = VALUE: the path's steps to its last one, which is assigned (assign). |
| [`varargout = subsref(obj, S)`](#plotnodesubsref) | obj.Name, obj.Name(args), obj(args): the node's own step first, then what follows on its result. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `done = assign(obj, name, rest, value)` | protected | obj.NAME&lt;REST&gt; = VALUE when NAME is the node's to assign; false when NAME is a step on the way (a figure, a panel, a part). |
| `names = dotMethods(~)` | protected | The methods called with a dot (each returns one value). |
| `[v, usedArgs] = dotOther(obj, name, args, called)` | protected | obj.NAME for a name that is no method or property: the node's own (a part, a part's property). |
| `names = dotProperties(~)` | protected | The properties read with a dot. |
| `names = dotSettable(~)` | protected | Of dotProperties, those assigned with a dot. |
| `s = nodeWord(obj)` | protected | What the node is, for a message: "the console", "figure unit_card", "panel psth_1", "the PSTH". |
| `v = parenGet(obj, args)` | protected | obj(ARGS): the node's own (a part's group). |
| `[v, used] = step(obj, S)` | private | What the first subscript of S gives on this node; USED subscripts were read (a call's arguments with its name). |

#### Method details

##### PlotNode.PlotNode

```matlab
obj = PlotNode(console, figureId, panelId, role, group)
```

One object of the command line's tree of an analysis app's figures: the syntax they share.

Source: [analysis/PlotNode.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/PlotNode.m)

<details><summary>Help text</summary>

```text
  EphysFigGenApp's Plots (a PlotConsole) is the root of a tree of
  objects, each a PlotNode: the console, a figure (PlotFigureNode), a
  panel of it (PlotPanelNode) and a part drawn in them (PlotPartNode:
  the PSTH line, an x label, the axes). This class gives them one
  syntax, so a whole path can be written, read and assigned in one
  line:

    p = app.Plots;
    p.Figure("unit_card").Panel("psth_1").rateFill.FaceColor           % read
    p.Figure("unit_card").Panel("psth_1").rateFill.FaceColor = "red";  % assign
    p.Figure("unit_card").Panel("psth_1").Settings.options.yLim = [0 50];

  A node holds no figure, only where it is: its console and the ids
  of its figure and panel, the role and group of its part. What it
  names is looked up each time it is used, so a node kept in a
  variable follows the app (an edit in the window, an Undo, a figure
  renamed), and says so when what it names is gone.

  How a path is read (subsref, subsasgn), one step at a time:
    .Name(args)   a method of the node (dotMethods: Figure, Panel,
                  Part, apply, set, ...), called with the arguments
    .Name         a property of the node (dotProperties: Id, Parts,
                  Settings, Immediate, ...)
    .name         anything else is the node's own (dotOther): a part
                  of a figure or panel by its role (.rateFill, .xlabel;
                  .rateFill("Go") one group of it), a property of a part
                  (.FaceColor)
    (args)        on the node itself (parenGet): a part's group
  and whatever follows is read on the result. An assignment walks
  the same steps to its last one and assigns there (assign): a
  property that can be set, a setting under Settings, a part's
  property. Every method called with a dot returns one value (a
  node, a table), so a path never ends in nothing.

  See also PlotConsole, PlotFigureNode, PlotPanelNode, PlotPartNode, EphysFigGenApp.

Constructor:
  A node of CONSOLE's tree at figure FIGUREID, panel PANELID, part ROLE, group GROUP ("" each: not that deep).
```

</details>

##### PlotNode.numArgumentsFromSubscript

```matlab
n = numArgumentsFromSubscript(~, ~, ~)
```

A path gives one value, and takes one.

##### PlotNode.subsasgn

```matlab
obj = subsasgn(obj, S, value)
```

obj.Path = VALUE: the path's steps to its last one, which is assigned (assign).

##### PlotNode.subsref

```matlab
varargout = subsref(obj, S)
```

obj.Name, obj.Name(args), obj(args): the node's own step first, then what follows on its result.
