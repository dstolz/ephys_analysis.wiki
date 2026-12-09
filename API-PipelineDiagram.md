`PipelineDiagram` draws a pipeline config as a standalone HTML page, in two views: `overview`, how data flows through the steps, and `detail`, every parameter of every step as an `EphysPipeline` run would use it. It is a static class that reads a config (and, for the recording's details, a dataset) and returns HTML. The pipeline app's Diagram tab shows these pages, and a script can write them without the app. Each box names the app control behind it, which a click opens in the app and which is plain in a saved page. In the detail view a **Leave out channels** box sits between the raw recording and the common reference: the channels every step leaves out (the dataset's bad channels while **Leave out bad channels** is ticked, and its Probe-tab exclusions). The overview names the bad channels left out on the recording's box. See [Drawing a config](Pipeline-Configs#drawing-a-config) and the [Diagram tab](Run-and-Flow-Tabs).

A third view, `manifest`, draws what a dataset's manifest says was done, where the other two draw what a config would do: the inputs, a box per step with the files it wrote, at four levels of detail (`steps`, `outputs`, `settings`, `parameters`). It is the [manifest viewer](API-ManifestViewerApp)'s Flow chart tab.

```matlab
cfg = EphysPipelineConfig.load("pipeline.json");
html = PipelineDiagram.overview(cfg, []);                 % [] = no dataset; HideUnused=true leaves out what the config does not use
writelines(html, "pipeline_overview.html");
html = PipelineDiagram.detail(cfg, ds, Layout="steps");   % every parameter, for the dataset ds
writelines(PipelineDiagram.manifest(ds), "flowchart.html");   % what was done to ds (also a manifest file or folder)
```

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/@PipelineDiagram/PipelineDiagram.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@PipelineDiagram/PipelineDiagram.m)

<!-- toc -->
**Contents**

- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [PipelineDiagram.PipelineDiagram](#pipelinediagrampipelinediagram)
  - [PipelineDiagram.detail](#pipelinediagramdetail)
  - [PipelineDiagram.manifest](#pipelinediagrammanifest)
  - [PipelineDiagram.overview](#pipelinediagramoverview)
  - [PipelineDiagram.zoomFrame](#pipelinediagramzoomframe)

<!-- /toc -->

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = PipelineDiagram()`](#pipelinediagrampipelinediagram) | Draw a pipeline config as an HTML page: every parameter, or the data flow. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`[html, summary] = detail(cfg, d, opts)`](#pipelinediagramdetail) | The pipeline diagram with every parameter, as a standalone HTML page. |
| [`[html, summary, model] = manifest(src, opts)`](#pipelinediagrammanifest) | A dataset manifest as a flow chart: what was done to the recording, at four levels of detail. |
| [`[html, summary, model] = overview(cfg, d, opts)`](#pipelinediagramoverview) | The pipeline diagram's overview: how data flows through the steps, as a standalone HTML page. |
| [`z = zoomFrame(key, initial, anchor)`](#pipelinediagramzoomframe) | The diagram pages' zoom and pan: a viewport, its buttons and script. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `L = channelsLeftOut(cfg, d)` | private folder | The channels every step leaves out, for the diagrams. |
| `[units, detected, what] = figureUse(acfg)` | private folder | What the Analysis step's figures read, and a line on them (overview, detail). |
| `s = gridCSS()` | private folder | The rules of a grid diagram's page: its legend, boxes, files, arrows and tracing. |
| `h = gridEdgeSVG(e, nameOf)` | private folder | One arrow: its path with rounded corners, a head on its target and |
| `s = gridEsc(s)` | private folder | HTML-escape, then typeset the ASCII arrows / comparisons / units. |
| `s = gridFit(s, maxW, px)` | private folder | S, cut short with an ellipsis if it is wider than MAXW. |
| `[N, E] = gridHide(N, E)` | private folder | Drop the disabled steps, the files not written, the arrows not |
| `h = gridJoin(parts)` | private folder | Concatenate a cell array of HTML strings. |
| `h = gridNodeSVG(n)` | private folder | One box (with its badge and text) and the files hung under it. |
| `[N, E, W, H] = gridPlace(N, E, opts)` | private folder | Size the boxes, put them on the grid and route the arrows. |
| `w = gridTextWidth(s, px)` | private folder | Rough width of S in Segoe UI at PX pixels (a little generous). |
| `s = gridTraceJS()` | private folder | Hovering (or focusing) a box lights its arrows and the boxes at their other ends. |
| `out = gridWrap(lines, maxW, px)` | private folder | Break each line at spaces to fit MAXW pixels (at PX font size); |
| `[C, E] = manifestCards(m, defaultProbe)` | private folder | What PipelineDiagram.manifest draws of a decoded manifest M. |

#### Method details

##### PipelineDiagram.PipelineDiagram

```matlab
obj = PipelineDiagram()
```

Draw a pipeline config as an HTML page: every parameter, or the data flow.

Source: [pipeline/@PipelineDiagram/PipelineDiagram.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@PipelineDiagram/PipelineDiagram.m)

<details><summary>Help text</summary>

```text
  Pure: it reads a config and, for the recording's details, a dataset,
  and returns HTML; nothing here touches a window. The pipeline app's
  (EphysPipelineApp) Diagram tab shows these pages
  (EphysPipelineApp.flowChartHTML / flowOverviewHTML call them), and a
  script can write them too:

    cfg = EphysPipelineConfig.load("pipeline.json");
    html = PipelineDiagram.overview(cfg, []);
    writelines(html, "pipeline_overview.html");

  Each box carries the name(s) of the app control(s) behind it
  (data-nav); in the app a click opens them, in a saved page the boxes
  are plain.

  PipelineDiagram.manifest draws a dataset's manifest in the same way: what
  was done, where the others draw what a config would do. The manifest
  viewer's Flow chart tab shows it (ManifestViewerApp).

  See also EphysPipelineApp, EphysPipelineConfig, EphysPipeline, ManifestViewerApp.
```

</details>

##### PipelineDiagram.detail

```matlab
[html, summary] = detail(cfg, d, opts)
```

The pipeline diagram with every parameter, as a standalone HTML page.

Source: [pipeline/@PipelineDiagram/detail.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@PipelineDiagram/detail.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |
| `d` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Layout` | `(1,1) string` | `"tree"` | `mustBeMember(opts.Layout, ["tree" "steps"])` |
| `HideUnused` | `(1,1) logical` | `false` |  |
| `Direction` | `(1,1) string` | `"vertical"` | `mustBeMember(opts.Direction, ["vertical" "horizontal"])` |

<details><summary>Help text</summary>

```text
  [HTML, SUMMARY] = PipelineDiagram.detail(CFG, D, Layout="tree") draws
  the pipeline config CFG (an EphysPipelineConfig) for the dataset D (an
  EphysDataset, or [] for none: its rate, channel count, probe and
  exclusions), so it mirrors what EphysPipeline would run. It is the
  pipeline app's Diagram tab, "Every parameter"
  (EphysPipelineApp.flowChartHTML), and works without the app.

  The detail view draws one tree from the raw
  recording. Under it, Leave out channels: the channels every step leaves
  out (the dataset's bad channels while Artifacts.ExcludeBadChannels is
  on, and its Probe-tab exclusions; EphysDataset.excludedChannels). The
  ICA denoising (the ICA section, when it is on) and then the common
  reference (the Reference section) come next, each drawn once. ICA is the
  first thing every step takes out of the recording as stored, before
  the local and the common reference: every step subtracts it once from its own read of the
  recording (the Signals it leaves out, such as the LFP, say so on their
  own branch). The tree then branches into Artifacts, Signals (LFP / MUA /
  SPIKE / AUX / digital events) and Spikes (threshold detection), and runs
  each through its stages, with their filter and detection parameters, to
  what the step writes. Sorting (the selected sorter on a .bin), Signals and Spikes
  hang from the artifact periods when they erase them from the recording
  before they read it: the .bin always, the amplifier data the LFP / MUA /
  SPIKE are derived from while Signals.BlankArtifacts, the trace spikes
  are detected on while Spikes.ArtifactMode is "erase"; otherwise the step
  hangs from the reference.
  Export and Analysis read outputs rather than the recording, so they
  hang from the file they read first: the Signals extract.
  Each step's branch starts with a box in its color. Stages the config
  leaves off are drawn dashed; disabled steps are faded. Artifact periods
  feeding Sorting / Signals / Spikes are marked in the Artifacts color.

  HideUnused=true leaves out what the config does not use: the stages it
  leaves off, and the boxes of a disabled step (the artifact periods stay
  while they are read; an enabled step hung from a hidden box moves up).

  Its Layout is "tree" (the one tree above) or "steps" (a tree of its own
  for each step that reads the recording, each from the recording box,
  then the steps hung from another step's output -- Sorting and Signals
  from the artifact periods too -- as downstream trees, each under the box
  it reads), as Layout says. Direction="horizontal" draws each tree from
  left to right instead of from top to bottom, one under the other.

  Each box names the control(s) that set what it shows (its node target,
  written into the page as data-nav). In the app a click on a box sends
  them to onFlowNavigate, which opens that control's tab; in a saved page
  the boxes are plain, because only the app calls the page's setup().

  The page draws in a viewport it zooms and pans (zoomFrame), opening at
  100% (left to right, from the recording at its left edge). SUMMARY is a
  one-line description.

  See also PipelineDiagram.overview, PipelineDiagram.zoomFrame,
  EphysPipelineApp.flowChartHTML, EphysDataset.deriveSignals,
  EphysDataset.detectSpikes, EphysDataset.detectArtifacts,
  EphysDataset.runKilosort.
```

</details>

##### PipelineDiagram.manifest

```matlab
[html, summary, model] = manifest(src, opts)
```

A dataset manifest as a flow chart: what was done to the recording, at four levels of detail.

Source: [pipeline/@PipelineDiagram/manifest.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@PipelineDiagram/manifest.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Level` | `(1,1) string` | `"outputs"` | `mustBeMember(opts.Level, ["steps" "outputs" "settings" "parameters"])` |
| `Direction` | `(1,1) string` | `"vertical"` | `mustBeMember(opts.Direction, ["vertical" "horizontal"])` |
| `HideNotRun` | `(1,1) logical` | `false` |  |
| `DefaultProbeFile` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [HTML, SUMMARY, MODEL] = PipelineDiagram.manifest(SRC) draws how the
  outputs of one dataset were made, as a standalone HTML page. SRC is a
  decoded manifest struct, an EphysDataset, a <Name>_manifest.json file or
  the recording folder that holds one. It is the manifest viewer's Flow chart
  tab (ManifestViewerApp), and works without it:

    writelines(PipelineDiagram.manifest(ds), "flowchart.html");

  Where PipelineDiagram.overview and .detail draw what a config would do, this
  draws what the manifest says was done. The inputs (the behavior session,
  the recording, the probe map) are on top, then a box per step with the
  files it wrote hung under it. An arrow runs from each input or output to
  every step that reads it, in the color of what it leaves. An arrow is
  dashed when the reader's record says it did not read it, and a step that
  has not run is faded, with the arrows into it.

  The page's buttons switch between the levels of detail. All four are in
  the page, so a saved file has them too:
    steps       the major steps and whether each ran
    outputs     and the files written, with what came of each step
    settings    and the settings that decide the result, in words
    parameters  and every value the manifest holds about each step
  Others switch its direction, top to bottom or left to right, also both
  in the page.

  Each level is laid out on its own for the size its boxes come to, on the
  same grid (gridPlace, as PipelineDiagram.overview): no box overlaps another
  and no arrow runs through one, the rows follow the flow of the data, and
  the arrows are ordered to cross as little as they can. A box's badge
  checks its file on disk now.

  Options:
    Level             the level the page opens on, "outputs" by default
    Direction         the direction it opens in, "vertical" (top to bottom,
                      the default) or "horizontal" (left to right)
    HideNotRun        leave out the steps not run and the arrows not read
    DefaultProbeFile  the probe a dataset without its own is used with

  SUMMARY is a one-line description. MODEL holds the geometry of each level
  in each direction, for tests: levels(k).name, .direction, .width, .height,
  .nodes (id, title, rect [x y w h], the box and the files hung under it) and
  .edges (from, to, on, dim, points, a [n x 2] polyline ending on the side of
  the target box its arrows enter).

  Errors: PipelineDiagram:manifest:Unreadable (a file that is not a readable
  manifest), ManifestViewerApp:NotFound (no such file or folder).

  See also ManifestViewerApp, ManifestText, EphysDataset.writeManifest,
  PipelineDiagram.overview, PipelineDiagram.zoomFrame.
```

</details>

##### PipelineDiagram.overview

```matlab
[html, summary, model] = overview(cfg, d, opts)
```

The pipeline diagram's overview: how data flows through the steps, as a standalone HTML page.

Source: [pipeline/@PipelineDiagram/overview.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@PipelineDiagram/overview.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |
| `d` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `HideUnused` | `(1,1) logical` | `false` |  |
| `Direction` | `(1,1) string` | `"vertical"` | `mustBeMember(opts.Direction, ["vertical" "horizontal"])` |

<details><summary>Help text</summary>

```text
  [HTML, SUMMARY, MODEL] = PipelineDiagram.overview(CFG, D) draws the
  pipeline config CFG (an EphysPipelineConfig) for the dataset D (an
  EphysDataset, or [] for none). It is the pipeline app's Diagram
  tab, "Data flow" (EphysPipelineApp.flowOverviewHTML), and works
  without the app.

  It draws every pipeline step
  (Probe check, Behavior, Artifacts, Sorting, Signals, Spikes, Export,
  Analysis) as one box, with the files it writes hung under it, below the inputs (the
  raw recording with its manifest, the Epsych2 sessions, the probe map).
  An arrow runs from each input or written file to every step that reads
  it, in the color of whatever wrote it. Copy outputs (the Transfer
  section: each dataset's outputs copied or moved elsewhere, in the
  background) is the last box, reading every file a step writes; it is
  faded while the section is off. An arrow the working config
  leaves off is dashed (Signals without BlankArtifacts does not read the
  artifact periods, Export reads the sorted units only with
  IncludeUnits, ...); a disabled step, and every arrow into it, is faded.
  PipelineDiagram.overview(CFG, D, HideUnused=true) leaves out what the
  config does not use: the disabled steps (an Artifacts step with detection
  off stays while its manual periods are read), the files not written, the
  arrows not read, and the inputs nothing then reads. The rows close up and
  the arrows are routed afresh.
  PipelineDiagram.overview(CFG, D, Direction="horizontal") draws it from left
  to right, a column per stage of the flow, instead of from top to bottom.

  The parameters themselves are on the "Every parameter" view
  (PipelineDiagram.detail). Hovering a box lights its arrows and the boxes at
  their other ends, in the app and in a saved page.

  The page is one SVG laid out here rather than by the browser, drawn at
  its own size in a viewport that opens fitted to it and zooms and pans
  (zoomFrame). The boxes
  sit on a fixed grid of five columns, a row per stage of the flow (the
  Analysis step alone in the next to last one, Copy outputs in the last), and
  the arrows are routed at right angles through the gaps between rows and
  columns: none runs through a box, and no two sources share a line
  (they may cross). Each gap between rows gives every source leaving it,
  and every target reached through a side lane, a track of its own; the
  tracks are ordered to cross as few arrows as they can.

  Each box names the control(s) behind it (data-nav), as on the detail
  view, so a click in the app opens them (onFlowNavigate). It reads only
  CFG, the dataset D and the Analysis step's analysis config (for which
  outputs its figures read). SUMMARY is a one-line description
  for the tab. MODEL holds the geometry the page draws, for tests:
    nodes  id, title, target, rect [x y w h] (the box and the files hung
           under it)
    edges  from, to (node ids), on (read under this config), dim (into a
           disabled step), points ([n x 2] polyline, ending on the top of
           the target box, or its left from left to right)

  See also PipelineDiagram.detail, PipelineDiagram.zoomFrame,
  EphysPipelineApp.flowOverviewHTML.
```

</details>

##### PipelineDiagram.zoomFrame

```matlab
z = zoomFrame(key, initial, anchor)
```

The diagram pages' zoom and pan: a viewport, its buttons and script.

Source: [pipeline/@PipelineDiagram/zoomFrame.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@PipelineDiagram/zoomFrame.m)

<details><summary>Help text</summary>

```text
  Z = PipelineDiagram.zoomFrame(KEY, INITIAL) returns what a diagram page
  (PipelineDiagram.detail, PipelineDiagram.overview) wraps its drawing in:
    open, close  HTML around the drawing: a viewport (filling the rest of
                 the page) with the zoom buttons, and the stage it moves
    css, js      the rules and the script (put the page's own after them)
  The stage is scaled and moved inside the viewport: the mouse wheel zooms
  about the pointer, a drag pans (the click that ends a drag opens no
  box), and the buttons zoom out, back to 100%, in, and fit the whole
  drawing in view (below the buttons). INITIAL is where a page starts:
  "fit" (the whole drawing) or "actual" (100%, from the top, centerd
  across, as the detail view's tree is). Until it is zoomed or panned,
  the page keeps that view as the viewport resizes.
  PipelineDiagram.zoomFrame(KEY, INITIAL, "left") shows 100% from the left
  edge, centered up and down, for a drawing that runs left to right from its
  root instead.

  The script defines flowZoom for the page's setup() (the app only):
    flowZoom.restore(v)   the view the page was last left in (from
                          htmlComponent.Data; ignored unless one)
    flowZoom.onChange(f)  f({key, auto, scale, x, y}) after each zoom or pan
                          (debounced); KEY names the page's view, AUTO is
                          "fit" / "actual" while the page follows one
    flowZoom.setView(m)   go to "fit" or "actual", for a page that changes
                          what the stage shows (PipelineDiagram.manifest)
  The app keeps them per view (FlowZoom, onFlowNavigate) and hands the
  last one back when it redraws the page (refreshFlowChart).

  A printed page is drawn whole, at 100%, without the buttons.
```

</details>
