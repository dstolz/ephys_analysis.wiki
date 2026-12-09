`EphysTraceViewer` is the multichannel trace view behind the pipeline app's [Visualize tab](Visualize-Tab): it draws one [`EphysTraceSource`](API-EphysTraceSource) into an axes as stacked lanes, with spike layers over it (sorted units and detected spikes, as ticks, as recolored traces or as stored waveforms on lanes of their own), digital events and shaded periods (artifacts). Only the window shown is read, with a window of margin each side, and each lane is reduced to one min / max pair per pixel column, so a draw costs about the same at any zoom and any recording length. A view read at full rate is at most `MaxReadSamples` (2^27 samples × channels, about 70 s of 64 channels at 30 kHz) wide; wider views, up to the whole recording, are drawn from the signal's [`EphysTraceEnvelope`](API-EphysTraceEnvelope), which the viewer builds in the background the first time it shows a source. It needs no app:

```matlab
v = EphysTraceViewer(ax, OverviewAxes=ax2);
v.setSource(EphysTraceSource.recording(ds), 1:64);
v.setLayers(EphysTraceViewer.unitLayer(ds.readSortedUnits()));
v.setView(10, 2);            % 10 .. 12 s
v.exportSVG("view.svg");     % the view shown, as vectors
```

`v.exportSVG(file)` saves the view shown as an SVG of vectors (a path per lane, the spikes on top, the events, the scale bar and the axes; not the shaded periods), and `fig = v.exportFigure()` draws the same into an invisible figure for `exportgraphics` (delete it when done). With `v.UnitFootprint = true`, a unit's spike is recolored on every lane its template reaches, not only on its peak channel; that needs the units read with every channel's template, `ds.readSortedUnits(FullTemplates=true)`.

**Source:** [`pipeline/EphysTraceViewer.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceViewer.m)

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/EphysTraceViewer.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceViewer.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [EphysTraceViewer.EphysTraceViewer](#ephystraceviewerephystraceviewer)
  - [EphysTraceViewer.autoScale](#ephystraceviewerautoscale)
  - [EphysTraceViewer.beginDrag](#ephystraceviewerbegindrag)
  - [EphysTraceViewer.defaultPalette](#ephystraceviewerdefaultpalette)
  - [EphysTraceViewer.delete](#ephystraceviewerdelete)
  - [EphysTraceViewer.detectedLayer](#ephystraceviewerdetectedlayer)
  - [EphysTraceViewer.dragTo](#ephystraceviewerdragto)
  - [EphysTraceViewer.emptyEvents](#ephystracevieweremptyevents)
  - [EphysTraceViewer.emptyLayers](#ephystracevieweremptylayers)
  - [EphysTraceViewer.endDrag](#ephystraceviewerenddrag)
  - [EphysTraceViewer.envelopeNote](#ephystraceviewerenvelopenote)
  - [EphysTraceViewer.eventLines](#ephystraceviewereventlines)
  - [EphysTraceViewer.eventPalette](#ephystraceviewereventpalette)
  - [EphysTraceViewer.exportFigure](#ephystraceviewerexportfigure)
  - [EphysTraceViewer.exportSVG](#ephystraceviewerexportsvg)
  - [EphysTraceViewer.handleKey](#ephystraceviewerhandlekey)
  - [EphysTraceViewer.handleScroll](#ephystraceviewerhandlescroll)
  - [EphysTraceViewer.isOver](#ephystraceviewerisover)
  - [EphysTraceViewer.jumpToEvent](#ephystraceviewerjumptoevent)
  - [EphysTraceViewer.maxWidth](#ephystraceviewermaxwidth)
  - [EphysTraceViewer.niceSpacing](#ephystraceviewernicespacing)
  - [EphysTraceViewer.panTime](#ephystraceviewerpantime)
  - [EphysTraceViewer.render](#ephystraceviewerrender)
  - [EphysTraceViewer.requestRender](#ephystraceviewerrequestrender)
  - [EphysTraceViewer.resetView](#ephystraceviewerresetview)
  - [EphysTraceViewer.scaleVoltage](#ephystraceviewerscalevoltage)
  - [EphysTraceViewer.scrollLanes](#ephystraceviewerscrolllanes)
  - [EphysTraceViewer.seekOverview](#ephystraceviewerseekoverview)
  - [EphysTraceViewer.setChannels](#ephystraceviewersetchannels)
  - [EphysTraceViewer.setEvents](#ephystraceviewersetevents)
  - [EphysTraceViewer.setEventShow](#ephystraceviewerseteventshow)
  - [EphysTraceViewer.setFirstLane](#ephystraceviewersetfirstlane)
  - [EphysTraceViewer.setLayerGroups](#ephystraceviewersetlayergroups)
  - [EphysTraceViewer.setLayers](#ephystraceviewersetlayers)
  - [EphysTraceViewer.setLayerStyle](#ephystraceviewersetlayerstyle)
  - [EphysTraceViewer.setSelection](#ephystraceviewersetselection)
  - [EphysTraceViewer.setSource](#ephystraceviewersetsource)
  - [EphysTraceViewer.setSpacing](#ephystraceviewersetspacing)
  - [EphysTraceViewer.setView](#ephystraceviewersetview)
  - [EphysTraceViewer.setVisibleLanes](#ephystraceviewersetvisiblelanes)
  - [EphysTraceViewer.signedExtreme](#ephystraceviewersignedextreme)
  - [EphysTraceViewer.unitLayer](#ephystraceviewerunitlayer)
  - [EphysTraceViewer.zoomTime](#ephystraceviewerzoomtime)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Axes` |  | SetAccess=private | the axes drawn into |
| `OverviewAxes` | = `[]` | SetAccess=private | optional strip: the whole recording |
| `Source` | = `[]` | SetAccess=private | EphysTraceSource, or [] (spikes only) |
| `Layers` | `struct` = `EphysTraceViewer.emptyLayers()` | SetAccess=private |  |
| `Events` | `struct` = `EphysTraceViewer.emptyEvents()` | SetAccess=private | event lines (eventLines) |
| `Channels` | `(1,:) double` = `double.empty(1,0)` | SetAccess=private | source columns, in lane order |
| `TStart` | `(1,1) double` = `0` | SetAccess=private | left edge of the view (s) |
| `TWidth` | `(1,1) double` = `2` | SetAccess=private | width of the view (s) |
| `Spacing` | `(1,1) double` = `100` | SetAccess=private | source units between lanes |
| `RasterSpacing` | `(1,1) double` = `NaN` | SetAccess=private | microvolts between own lanes, for stored waveforms (NaN = pick at the next draw) |
| `FirstLane` | `(1,1) double` = `1` | SetAccess=private | top lane shown |
| `EventJump` | `struct` = `struct('name', {}, 'index', {}, 'count', {}, 't', {}, 'tStart', {}, 'width', {})` | SetAccess=private | The last jumpToEvent (empty until one): the line's name, the onset's index of count, its time t, and the view it set (tStart, width; the view has not moved since while they match it). |
| `LastRender` | `struct` = `struct('bin', NaN, 'read', false, 'level', 0, 'seconds', 0, 'nSpikes', 0, 'styles', strings(1, 0), 'notes', strings(1, 0 …` | SetAccess=private | The last draw: its bin (samples), whether it read the source at full rate, the envelope level it was drawn from (0: the samples themselves), its time, spikes, spike styles, notes and error. |
| `Envelope` | = `[]` | SetAccess=private | EphysTraceEnvelope of Source ([] = none) |
| `VisibleLanes` | `(1,1) double {mustBePositive}` = `16` |  | lanes shown at once |
| `LaneColors` | = `[]` |  | [numel(Channels) x 3]; [] = TraceColor |
| `LaneBreaks` | `(1,:) double` = `double.empty(1,0)` |  | dotted line below these trace lanes |
| `TraceColor` | `(1,3) double` = `[0.15 0.15 0.15]` |  |  |
| `Mode` | `(1,1) string {mustBeMember(Mode, ["traces" "heatmap"])}` = `"traces"` |  |  |
| `Colormap` | `(1,1) string` = `"turbo"` |  |  |
| `Filter` | `struct` = `struct('type', "", 'cutoff', [], 'order', 4)` |  | display filter ("" = none) |
| `Reference` | `(1,1) string {mustBeMember(Reference, ["none" "car" "cmr"])}` = `"none"` |  | across the channels shown |
| `RemoveOffset` | `(1,1) logical` = `true` |  | center each lane on its median in view |
| `Shading` | `struct` = `struct('intervals', {}, 'color', {}, 'alpha', {})` |  | shaded periods (s) |
| `EventOverlay` | `(1,1) logical` = `false` |  | event onsets / offsets drawn across the lanes |
| `EventStrip` | `(1,1) logical` = `false` |  | event lines drawn as TTL traces above the lanes |
| `EventRowPixels` | `(1,1) double {mustBePositive}` = `16` |  | height of a TTL row (at most 40% of the plot together) |
| `EventJumpLead` | `(1,1) double {mustBeInRange(EventJumpLead, 0, 1)}` = `0.25` |  | where jumpToEvent puts the onset (fraction of the window) |
| `Duration` | `(1,1) double` = `NaN` |  | time axis length without a source (s) |
| `DefaultWidth` | `(1,1) double` = `2` |  | window of resetView (s) |
| `MaxReadSamples` | `(1,1) double` = `2^27` |  | samples x channels one draw may read |
| `CacheSamples` | `(1,1) double` = `2^26` |  | samples x channels kept at full rate |
| `PieceSamples` | `(1,1) double` = `2^23` |  | samples x channels per read |
| `MaxWaveforms` | `(1,1) double` = `4000` |  | more spikes in view: ticks |
| `UnitFootprint` | `(1,1) logical` = `false` |  | units' waveforms on every channel of their footprint, not only the peak's |
| `RenderDelay` | `(1,1) double` = `0.03` |  | merge interactions this close (s); 0 = draw at once |
| `BuildEnvelope` | `(1,1) logical` = `true` |  | build a source's envelope in the background when it has none |
| `ViewChangedFcn` | = `[]` |  | f(viewer) after the view changes |
| `EnvelopeChangedFcn` | = `[]` |  | f(viewer) as the envelope's build goes on, and when it ends |
| `BusyFcn` | = `[]` |  | f(message) before a long read, f("") after |
| `Palette` | `(:,3) double` = `EphysTraceViewer.defaultPalette()` |  |  |
| `TotalDuration` |  | Dependent | the time axis: the source's length, else Duration (s) |
| `NumLanes` |  | Dependent | trace lanes + raster lanes |
| `TraceLines` | = `gobjects(0, 1)` | Access=private |  |
| `SpikeLines` | = `gobjects(0, 1)` | Access=private | waveforms, one line per palette color |
| `TickLines` | = `gobjects(0, 1)` | Access=private | ticks, one line per palette color |
| `TickHalo` | = `gobjects(0)` | Access=private | every tick, wider, in the axes' color behind them |
| `EventMarks` | = `gobjects(0, 1)` | Access=private | per event line: onsets (2i-1), offsets (2i) |
| `EventTraces` | = `gobjects(0, 1)` | Access=private | per event line: its TTL trace |
| `StripLine` | = `gobjects(0)` | Access=private | between the TTL rows and the lanes |
| `StripBase` | `(1,1) double` = `0.5` | Access=private | y of the top lanes' edge (the TTL rows sit above) |
| `ShadePatches` | = `gobjects(0, 1)` | Access=private |  |
| `Image` | = `gobjects(0)` | Access=private |  |
| `BreakLine` | = `gobjects(0)` | Access=private |  |
| `SelectPatch` | = `gobjects(0)` | Access=private |  |
| `ScaleLine` | = `gobjects(0)` | Access=private |  |
| `ScaleText` | = `gobjects(0)` | Access=private |  |
| `Message` | = `gobjects(0)` | Access=private |  |
| `Overview` | = `[]` | Access=private | EphysTraceOverview on OverviewAxes ([] = none) |
| `Env` | = `[]` | Access=private | reduced samples: key, b, r0, mn, mx, offset, set, level (0: from full rate) |
| `Cache` | = `[]` | Access=private | processed full-rate samples: key, r0, X, set |
| `Drawn` | = `[]` | Access=private | what the axes show: span, b |
| `LastDraw` | = `[]` | Access=private | the last draw's trace samples T, lanes, vis, span (exportSVG) |
| `Timer` | = `[]` | Access=private |  |
| `AxesListener` | = `[]` | Access=private | deletes the viewer with its axes |
| `Drag` | = `[]` | Access=private |  |
| `AutoPending` | `(1,1) logical` = `true` | Access=private |  |
| `Rate` | = `[]` | Access=private | overview spike density ([] = work it out at the next draw) |
| `InRender` | `(1,1) logical` = `false` | Access=private | a draw is under way |
| `RenderAgain` | `(1,1) logical` = `false` | Access=private | a draw was asked for during it |
| `NoEnvelope` | `(1,1) string` = `""` | Access=private | key of the source whose envelope could not be made |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysTraceViewer(ax, opts)`](#ephystraceviewerephystraceviewer) | Fast multichannel trace view with spike overlays, one window at a time. |

#### Public methods

| Method | Description |
| --- | --- |
| [`autoScale(obj)`](#ephystraceviewerautoscale) | Pick Spacing from the signal in view, RasterSpacing from the waveforms (and draw). |
| [`beginDrag(obj, point)`](#ephystraceviewerbegindrag) | Start panning at POINT (figure pixels). |
| [`delete(obj)`](#ephystraceviewerdelete) |  |
| [`dragTo(obj, point)`](#ephystraceviewerdragto) | Pan so the content follows the pointer to POINT (figure pixels). |
| [`moved = endDrag(obj)`](#ephystraceviewerenddrag) | Finish a pan; MOVED is false for a click that did not move. |
| [`s = envelopeNote(obj)`](#ephystraceviewerenvelopenote) | What the status line says of the source's envelope ("" when nothing). |
| [`fig = exportFigure(obj, opts)`](#ephystraceviewerexportfigure) | The view shown, in an invisible figure of its own, for export. |
| [`file = exportSVG(obj, file, opts)`](#ephystraceviewerexportsvg) | Save the view shown as an SVG of vectors. |
| [`tf = handleKey(obj, key, mods)`](#ephystraceviewerhandlekey) | Act on KEY (a KeyData.Key) with modifiers MODS; TF = taken. |
| [`handleScroll(obj, count, mods, t)`](#ephystraceviewerhandlescroll) | A wheel turn of COUNT notches with modifiers MODS at time T. |
| [`tf = isOver(obj, fig, ax)`](#ephystraceviewerisover) | True when FIG's pointer is inside AX (default the trace axes). |
| [`[t, k, n] = jumpToEvent(obj, name, direction)`](#ephystraceviewerjumptoevent) | Show the next (DIRECTION 1) or previous (-1) onset of event line NAME. |
| [`w = maxWidth(obj)`](#ephystraceviewermaxwidth) | The widest view (s). |
| [`panTime(obj, frac)`](#ephystraceviewerpantime) | Move the view by FRAC of its width. |
| [`render(obj)`](#ephystraceviewerrender) | Draw the view now (reading what is not in memory). |
| [`requestRender(obj)`](#ephystraceviewerrequestrender) | Draw soon, merging requests that come faster than RenderDelay. |
| [`resetView(obj)`](#ephystraceviewerresetview) | DefaultWidth from the current start, top lane, automatic scale. |
| [`scaleVoltage(obj, f)`](#ephystraceviewerscalevoltage) | Traces, and the waveforms on their own lanes, F times taller. |
| [`scrollLanes(obj, n)`](#ephystraceviewerscrolllanes) | Move the lanes shown by N (positive = further down). |
| [`seekOverview(obj, t)`](#ephystraceviewerseekoverview) | Center the view on T seconds. |
| [`setChannels(obj, channels, colors, breaks)`](#ephystraceviewersetchannels) | Lanes: source columns CHANNELS, their COLORS ([] = one color), BREAKS. |
| [`setEvents(obj, events)`](#ephystraceviewersetevents) | Event lines to draw (an eventLines struct; [] = none). |
| [`setEventShow(obj, show)`](#ephystraceviewerseteventshow) | Which event lines are drawn (SHOW, one per line). |
| [`setFirstLane(obj, k)`](#ephystraceviewersetfirstlane) | Show lanes from K. |
| [`setLayerGroups(obj, name, show, order)`](#ephystraceviewersetlayergroups) | Which units / channels of layer NAME are drawn (SHOW), and their lane ORDER. |
| [`setLayers(obj, layers)`](#ephystraceviewersetlayers) | Spike layers to overlay (unitLayer / detectedLayer structs). |
| [`setLayerStyle(obj, name, style, placement)`](#ephystraceviewersetlayerstyle) | STYLE ("ticks" \| "waveforms" \| "off") and PLACEMENT of layer NAME. |
| [`setSelection(obj, iv)`](#ephystraceviewersetselection) | Shade [t0 t1] as a selection being made ([] = none). |
| [`setSource(obj, src, channels)`](#ephystraceviewersetsource) | Show SRC (an EphysTraceSource, or [] for none) on CHANNELS. |
| [`setSpacing(obj, s)`](#ephystraceviewersetspacing) | S source units (microvolts) between neighboring lanes. |
| [`setView(obj, t0, width)`](#ephystraceviewersetview) | Show T0 .. T0+WIDTH seconds (clamped to the recording). |
| [`setVisibleLanes(obj, n)`](#ephystraceviewersetvisiblelanes) | Show N lanes at once. |
| [`zoomTime(obj, f, anchor)`](#ephystraceviewerzoomtime) | The view F times wider, ANCHOR (s; default the center) staying put. |

#### Static methods

| Method | Description |
| --- | --- |
| [`P = defaultPalette()`](#ephystraceviewerdefaultpalette) | Twelve spike colors, distinct from the gray traces. |
| [`L = detectedLayer(detected, opts)`](#ephystraceviewerdetectedlayer) | A spike layer of detected spikes (the spikes file's DETECTED struct). |
| [`E = emptyEvents()`](#ephystracevieweremptyevents) | The struct every event line has (no lines). |
| [`L = emptyLayers()`](#ephystracevieweremptylayers) | The struct every spike layer has (no layers). |
| [`E = eventLines(events, eventFs, opts)`](#ephystraceviewereventlines) | Event lines from a digital-input events struct. |
| [`P = eventPalette()`](#ephystraceviewereventpalette) | Colors of the event lines, apart from the spikes' palette. |
| [`s = niceSpacing(v)`](#ephystraceviewernicespacing) | V rounded up to 1, 2 or 5 times a power of ten. |
| [`E = signedExtreme(mn, mx)`](#ephystraceviewersignedextreme) | Of each bin's minimum MN and maximum MX, the one farther from zero. |
| [`L = unitLayer(units, opts)`](#ephystraceviewerunitlayer) | A spike layer of sorted units (the readSortedUnits / readPhyUnits struct). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `s = autoSpacing(obj, env, cols)` | private | Twice the 99th percentile of \|signal\| in view, across the lanes, rounded up. |
| `busy(obj, msg)` | private |  |
| `clampView(obj)` | private | Keep the view inside the recording and its width inside the limits. |
| `k = dataKey(obj)` | private | Changes whenever the processed samples would. |
| `drawBreaks(obj, span, lanes, vis)` | private |  |
| `drawEvents(obj, span, S)` | private | Each event line shown: its onsets (solid) and offsets (dotted) |
| `drawShading(obj, span, lanes)` | private |  |
| `R = drawSpikes(obj, T, lanes, vis, span, R)` | private | Ticks and waveforms of every layer: per palette color one |
| `drawTraces(obj, T, lanes, vis)` | private | The visible trace lanes: one line per lane color, or the heatmap. |
| `drawView(obj)` | private | render's draw. |
| `dropEnvelope(obj)` | private | Let go of the envelope (its build stops) and what was drawn from it. |
| `env = ensureEnvelope(obj, b)` | private | The reduced samples covering the view plus its margin, at bin |
| `tf = envelopeInUse(obj)` | private | True when views wider than one full-rate read are drawn from |
| `fillPool(obj, pool, X, Y)` | private | The non-empty X{c}, Y{c} as lines of POOL in palette color c; |
| `pad = filterPad(obj)` | private | Samples read beyond each end so the display filter settles. |
| `env = fromEnvelope(obj, b)` | private | As ensureEnvelope, from the source's envelope (Envelope): the |
| `hidePooled(obj, pool, i)` | private | Empty and hide line I of POOL, when it was ever made. |
| `y = laneExtent(obj)` | private | [bottom top] of every lane, for shading that covers them all. |
| `off = laneOffsets(obj, env, view)` | private | Each lane's median over the rows VIEW of ENV (RemoveOffset), else 0. |
| `L = laneTable(obj)` | private | Every lane: kind (1 trace, 2 raster), column or layer + group, label. |
| `notifyView(obj)` | private |  |
| `placeScale(obj)` | private | A bar one lane tall at the view's right edge, labeled with Spacing. |
| `h = poolLine(obj, pool, i)` | private | Line I of POOL ("TraceLines" \| "SpikeLines" \| "TickLines" \| |
| `s = rasterSpacing(obj)` | private | Microvolts between own lanes for the stored waveforms: picked |
| `R = rate(obj)` | private | Spike density of the layers shown over the whole recording, |
| `X = readProcessed(obj, a, z, set)` | private | Rows [A, Z) of the channels SET, display-referenced and filtered. |
| `[mn, mx, didRead] = reduceRows(obj, a, z, b, set, key)` | private | Rows [A, Z) of the channels SET, processed, as min / max per B rows. |
| `restack(obj)` | private | Front to back: text, scale, selection, spike waveforms, ticks |
| `[P, R] = spikeGeometry(obj, T, lanes, vis, span, R, by)` | private | The spikes of every layer drawn over SPAN, as pieces: BY |
| `S = stripRows(obj, vis)` | private | The lanes' bottom and top edges (bottom, base) and the TTL rows |
| `syncEnvelope(obj)` | private | The envelope of the source shown: kept while the source reads |
| `[T, R] = traceSlice(obj, span, vis, lanes, R)` | private | The samples of the visible trace lanes over SPAN, reduced to |
| `updateOverview(obj)` | private | The strip: the time axis, the signal (from the envelope, once |
| `updateOverviewView(obj)` | private |  |
| `updateRate(obj)` | private | Forget the spike density; the next draw works it out (rate). |
| `s = widthNote(obj)` | private | Why the view is no wider, when it is as wide as one full-rate |

#### Method details

##### EphysTraceViewer.EphysTraceViewer

```matlab
obj = EphysTraceViewer(ax, opts)
```

Fast multichannel trace view with spike overlays, one window at a time.

Source: [pipeline/EphysTraceViewer.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/EphysTraceViewer.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ax` | `(1,1)` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `OverviewAxes` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  V = EphysTraceViewer(AX) draws into the axes AX (a uiaxes or axes):
  one continuous signal (an EphysTraceSource: the recording, the
  Sorting .bin, or a derived LFP / MUA / SPIKE / AUX signal) as stacked
  lanes, spike layers over it (sorted units, detected spikes) and
  shaded periods (artifacts). It is what the app's Visualize tab shows.

    v = EphysTraceViewer(ax, OverviewAxes=ax2);
    v.setSource(EphysTraceSource.recording(ds), 1:64);
    v.setLayers(EphysTraceViewer.unitLayer(ds.readSortedUnits()));
    v.setView(10, 2);            % 10 .. 12 s

  Speed
  -----
  Only the window shown is read, with one window of margin on each
  side (less when a wide window would read more than MaxReadSamples),
  and each lane is reduced to one min / max pair per pixel column, so a
  draw costs about the same at any zoom and never scales with the
  recording's length. Panning inside the margin moves the axes limits
  only; a zoom or a pan past the margin draws again from the samples
  kept in memory (CacheSamples) and reads the disk only for rows it
  does not hold. Lanes of one color are drawn as one line, and each
  spike color as one line, so the number of graphics objects stays
  small whatever the channel or unit count. Interactions that arrive
  faster than a draw are merged (RenderDelay).

  Wider views: the envelope
  -------------------------
  A view read at full rate is at most MaxReadSamples wide. For each
  source it shows, the viewer keeps an EphysTraceEnvelope: the min /
  max of every channel over blocks of samples, at several block sizes,
  cached in a file next to the dataset's outputs and, when there is
  none yet (BuildEnvelope), built in the background while the viewer
  is used (EnvelopeChangedFcn hears how far it is, envelopeNote says
  it in words). Once it is built, a view wider than one full-rate read
  - up to the whole recording - is drawn from its coarsest level with
  a block per pixel column or less, as the samples are stored (so only
  with no display Filter and Reference "none"; with either, the view
  stays within one full-rate read), and the overview strip draws the
  signal itself: per pixel column the median, over the lanes'
  channels, of each channel's min and max about its own middle. The
  strip (OverviewAxes) is an EphysTraceOverview: the signal, the
  spike density, the shaded periods and the view.

  Lanes
  -----
  Lane k is centerd at y = -(k-1), one unit apart; a signal value v is
  drawn at center + (v - offset) / Spacing, so Spacing is the voltage
  between neighboring lanes (source units, microvolts). The trace
  lanes (Channels, in order) come first; a spike layer placed on its
  own lanes ("raster") adds one lane per unit or channel after them.
  Row k of the source is drawn at (k-1)/Fs s and a spike at its time,
  so both share the recording's clock. A binned point is drawn at its
  bin's first sample.

  Spike layers (unitLayer, detectedLayer) are drawn as
    "ticks"      a tick per spike: in the top half of its channel's
                 trace lane (detected spikes: the bottom half), or
                 across its own lane. Ticks are 2 points wide, edged in
                 the axes' color and drawn in front of the traces,
                 so a dense trace does not hide them
    "waveforms"  on a trace lane, the trace itself is recolored over
                 each spike's window (as phy's trace view does); on
                 its own lane (or with no trace), the stored waveform:
                 the detected snippet, or the unit's template. Stored
                 waveforms in microvolts are drawn RasterSpacing
                 apart, a scale of their own picked from the layers'
                 waveforms (LastRender.notes gives it), not the
                 traces' Spacing. More than MaxWaveforms spikes in
                 view, or a trace below 10 kHz, fall back to ticks
                 (LastRender.notes says so). With UnitFootprint, a
                 sorted unit's spike is recolored on every trace lane
                 of its footprint (the channels its template reaches,
                 unitLayer), not only on its peak channel's
  Each unit or channel takes a color of Palette.

  exportSVG(FILE) saves the view shown as an SVG of vectors: a path
  per trace lane, a path per unit or channel on top of them, the
  event lines, the scale bar and the axes; not the shaded periods.
  exportFigure draws the same into an invisible figure of its own
  (for exportgraphics to another format, or edits first).

  Events (setEvents, eventLines): digital-input lines, each drawn
    over the traces   (EventOverlay) a solid line at every onset and
                      a dotted one at every offset, across the lanes
    above the traces  (EventStrip) as a TTL trace, one row per line
                      (EventRowPixels tall) above the top lane
  An event line's ON is its first on row and OFF the first row after
  it, on the traces' clock, so a marker sits on the sample it names.
  jumpToEvent steps the view to a line's next or previous onset,
  shown EventJumpLead of the way into the window.

  Interaction (the app routes the figure's events here)
  -----------------------------------------------------
    handleScroll(count, mods, t)  wheel: zoom time about T; Ctrl: scale
                                  the voltage; Shift: scroll the lanes
    handleKey(key, mods)          arrows: pan time / scale voltage;
                                  Shift+arrows: zoom time / scroll lanes;
                                  Ctrl+left/right, PageUp/Down, p/n:
                                  a window; Home/End; +/-: voltage;
                                  a: auto scale; r: reset
    beginDrag / dragTo / endDrag  drag to pan time (and lanes)
    seekOverview(t)               center the view on T (overview strip)
  and programmatically: setView, zoomTime, panTime, scaleVoltage,
  setSpacing, autoScale, scrollLanes, setVisibleLanes, resetView,
  jumpToEvent; setEvents / setEventShow with EventOverlay / EventStrip;
  maxWidth (the widest view) and envelopeNote.

  See also EphysTraceSource, EphysPipelineApp.
```

</details>

##### EphysTraceViewer.autoScale

```matlab
autoScale(obj)
```

Pick Spacing from the signal in view, RasterSpacing from the waveforms (and draw).

##### EphysTraceViewer.beginDrag

```matlab
beginDrag(obj, point)
```

Start panning at POINT (figure pixels).

##### EphysTraceViewer.defaultPalette

```matlab
P = defaultPalette()
```

Twelve spike colors, distinct from the gray traces.

##### EphysTraceViewer.delete

```matlab
delete(obj)
```

##### EphysTraceViewer.detectedLayer

```matlab
L = detectedLayer(detected, opts)
```

A spike layer of detected spikes (the spikes file's DETECTED struct).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `detected` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `"Detected spikes"` |  |
| `Style` | `(1,1) string` | `"ticks"` |  |
| `Placement` | `(1,1) string` | `"channels"` |  |
| `Palette` | `(:,3) double` | `EphysTraceViewer.defaultPalette()` |  |

<details><summary>Help text</summary>

```text
  One lane per channel, colored by channel; the waveforms are
  the stored snippets (detected.wf) when there are any, and a
  channel's wfPeak the median of its snippets' largest
  absolute values.
```

</details>

##### EphysTraceViewer.dragTo

```matlab
dragTo(obj, point)
```

Pan so the content follows the pointer to POINT (figure pixels).

##### EphysTraceViewer.emptyEvents

```matlab
E = emptyEvents()
```

The struct every event line has (no lines).

<details><summary>Help text</summary>

```text
  name, on / off [k x 1] (s, the traces' clock: the first on row
  and the first row after it), color, show.
```

</details>

##### EphysTraceViewer.emptyLayers

```matlab
L = emptyLayers()
```

The struct every spike layer has (no layers).

##### EphysTraceViewer.endDrag

```matlab
moved = endDrag(obj)
```

Finish a pan; MOVED is false for a click that did not move.

##### EphysTraceViewer.envelopeNote

```matlab
s = envelopeNote(obj)
```

What the status line says of the source's envelope ("" when nothing).

<details><summary>Help text</summary>

```text
  While it is built, how far along; when the build failed, why.
```

</details>

##### EphysTraceViewer.eventLines

```matlab
E = eventLines(events, eventFs, opts)
```

Event lines from a digital-input events struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `events` |  | *(required)* |  |
| `eventFs` | `(1,1) double` | `NaN` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Palette` | `(:,3) double` | `EphysTraceViewer.eventPalette()` |  |

<details><summary>Help text</summary>

```text
  EVENTS has one field per line, [k x 2] [t_on t_off] seconds at
  t = row/EVENTFS (the first and last on rows, as the readers,
  digitalLinePolarity and the Signals step's extract give them).
  On the traces' clock, (row-1)/Fs, a line turns on at
  t_on - 1/EVENTFS and off at t_off (the first row after its
  last on row). EVENTFS NaN (unknown) leaves the times as they
  are. Each line takes a color of Palette.
```

</details>

##### EphysTraceViewer.eventPalette

```matlab
P = eventPalette()
```

Colors of the event lines, apart from the spikes' palette.

##### EphysTraceViewer.exportFigure

```matlab
fig = exportFigure(obj, opts)
```

The view shown, in an invisible figure of its own, for export.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Size` | `(1,2) double` | `[NaN NaN]` |  |

<details><summary>Help text</summary>

```text
  FIG = V.exportFigure() draws the window and lanes on screen
  into a new invisible figure (delete it when done): the
  traces, one line per lane (Tag "trace", DisplayName the
  lane's name; in heatmap mode the heatmap, as an image); the
  spikes on top of them, one line per unit or channel shown
  (Tag "<layer kind>:<ticks|waveforms>", DisplayName its label;
  its ticks or waveforms in its color, as drawn, with
  UnitFootprint on every lane of the footprint); the event
  lines over the traces and the TTL rows above them; the
  dotted lane breaks, the scale bar, the lane names and the
  time axis. Every line is cut at the window's edges. The
  shaded periods (artifacts), a selection being made, the
  overview strip and the ticks' halo are left out. Size=
  [width height] in pixels (default the plot's on screen).
```

</details>

##### EphysTraceViewer.exportSVG

```matlab
file = exportSVG(obj, file, opts)
```

Save the view shown as an SVG of vectors.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Size` | `(1,2) double` | `[NaN NaN]` |  |

<details><summary>Help text</summary>

```text
  V.exportSVG(FILE) writes exportFigure's picture of the view
  to FILE (".svg" added when missing) and returns FILE.
  Size= as exportFigure.
```

</details>

##### EphysTraceViewer.handleKey

```matlab
tf = handleKey(obj, key, mods)
```

Act on KEY (a KeyData.Key) with modifiers MODS; TF = taken.

##### EphysTraceViewer.handleScroll

```matlab
handleScroll(obj, count, mods, t)
```

A wheel turn of COUNT notches with modifiers MODS at time T.

##### EphysTraceViewer.isOver

```matlab
tf = isOver(obj, fig, ax)
```

True when FIG's pointer is inside AX (default the trace axes).

##### EphysTraceViewer.jumpToEvent

```matlab
[t, k, n] = jumpToEvent(obj, name, direction)
```

Show the next (DIRECTION 1) or previous (-1) onset of event line NAME.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `direction` | `(1,1) double` | *(required)* | `mustBeMember(direction, [-1 1])` |

<details><summary>Help text</summary>

```text
  The onset is put EventJumpLead of the way into the window, the
  width kept. The step counts from the onset last jumped to while
  the view has not moved since (so a view held at either end of
  the recording still steps one onset at a time), else from the
  point EventJumpLead into the view. T is the onset shown, K its
  number and N the line's onsets; T and K are [] (the view left
  alone) when there is no such onset.
```

</details>

##### EphysTraceViewer.maxWidth

```matlab
w = maxWidth(obj)
```

The widest view (s).

<details><summary>Help text</summary>

```text
  The whole recording once the source's envelope is built and
  the samples are drawn as stored (no display Filter, Reference
  "none"); else what one full-rate read allows (MaxReadSamples).
```

</details>

##### EphysTraceViewer.niceSpacing

```matlab
s = niceSpacing(v)
```

V rounded up to 1, 2 or 5 times a power of ten.

##### EphysTraceViewer.panTime

```matlab
panTime(obj, frac)
```

Move the view by FRAC of its width.

##### EphysTraceViewer.render

```matlab
render(obj)
```

Draw the view now (reading what is not in memory).

<details><summary>Help text</summary>

```text
  A draw asked for while one is under way (by a callback run
  in its drawnow, such as the envelope's build ending) follows
  it.
```

</details>

##### EphysTraceViewer.requestRender

```matlab
requestRender(obj)
```

Draw soon, merging requests that come faster than RenderDelay.

##### EphysTraceViewer.resetView

```matlab
resetView(obj)
```

DefaultWidth from the current start, top lane, automatic scale.

##### EphysTraceViewer.scaleVoltage

```matlab
scaleVoltage(obj, f)
```

Traces, and the waveforms on their own lanes, F times taller.

##### EphysTraceViewer.scrollLanes

```matlab
scrollLanes(obj, n)
```

Move the lanes shown by N (positive = further down).

##### EphysTraceViewer.seekOverview

```matlab
seekOverview(obj, t)
```

Center the view on T seconds.

##### EphysTraceViewer.setChannels

```matlab
setChannels(obj, channels, colors, breaks)
```

Lanes: source columns CHANNELS, their COLORS ([] = one color), BREAKS.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `channels` | `(1,:) double` | *(required)* |  |
| `colors` |  | `[]` |  |
| `breaks` | `(1,:) double` | `double.empty(1,0)` |  |

##### EphysTraceViewer.setEvents

```matlab
setEvents(obj, events)
```

Event lines to draw (an eventLines struct; [] = none).

##### EphysTraceViewer.setEventShow

```matlab
setEventShow(obj, show)
```

Which event lines are drawn (SHOW, one per line).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `show` | `(1,:) logical` | *(required)* |  |

##### EphysTraceViewer.setFirstLane

```matlab
setFirstLane(obj, k)
```

Show lanes from K.

##### EphysTraceViewer.setLayerGroups

```matlab
setLayerGroups(obj, name, show, order)
```

Which units / channels of layer NAME are drawn (SHOW), and their lane ORDER.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `show` | `(1,:) logical` | *(required)* |  |
| `order` | `(1,:) double` | `[]` |  |

##### EphysTraceViewer.setLayers

```matlab
setLayers(obj, layers)
```

Spike layers to overlay (unitLayer / detectedLayer structs).

##### EphysTraceViewer.setLayerStyle

```matlab
setLayerStyle(obj, name, style, placement)
```

STYLE ("ticks" \| "waveforms" \| "off") and PLACEMENT of layer NAME.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `style` | `(1,1) string` | *(required)* | `mustBeMember(style, ["ticks" "waveforms" "off"])` |
| `placement` | `(1,1) string` | `"channels"` | `mustBeMember(placement, ["channels" "raster"])` |

##### EphysTraceViewer.setSelection

```matlab
setSelection(obj, iv)
```

Shade [t0 t1] as a selection being made ([] = none).

##### EphysTraceViewer.setSource

```matlab
setSource(obj, src, channels)
```

Show SRC (an EphysTraceSource, or [] for none) on CHANNELS.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` |  | `[]` |  |
| `channels` | `(1,:) double` | `[]` |  |

<details><summary>Help text</summary>

```text
  CHANNELS: source columns in lane order (default all). A new
  source is scaled automatically at its first draw. Its
  envelope is looked for (and, with BuildEnvelope, built in the
  background); the build of the previous source's stops.
```

</details>

##### EphysTraceViewer.setSpacing

```matlab
setSpacing(obj, s)
```

S source units (microvolts) between neighboring lanes.

##### EphysTraceViewer.setView

```matlab
setView(obj, t0, width)
```

Show T0 .. T0+WIDTH seconds (clamped to the recording).

##### EphysTraceViewer.setVisibleLanes

```matlab
setVisibleLanes(obj, n)
```

Show N lanes at once.

##### EphysTraceViewer.signedExtreme

```matlab
E = signedExtreme(mn, mx)
```

Of each bin's minimum MN and maximum MX, the one farther from zero.

<details><summary>Help text</summary>

```text
  What a heatmap of a min / max envelope colors a bin by, so a
  peak of either sign keeps its size and its sign (the
  viewer's heatmap, and the Artifacts plot's in the app).
```

</details>

##### EphysTraceViewer.unitLayer

```matlab
L = unitLayer(units, opts)
```

A spike layer of sorted units (the readSortedUnits / readPhyUnits struct).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `units` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Order` | `(1,:) double` | `[]` |  |
| `FootprintFraction` | `(1,1) double` | `0.25` | `mustBeInRange(opts.FootprintFraction, 0, 1)` |
| `Name` | `(1,1) string` | `"Sorted units"` |  |
| `Style` | `(1,1) string` | `"ticks"` |  |
| `Placement` | `(1,1) string` | `"channels"` |  |
| `Palette` | `(:,3) double` | `EphysTraceViewer.defaultPalette()` |  |

<details><summary>Help text</summary>

```text
  Order= gives the units' lane order (default by peak channel,
  then id). Each unit's lane label is its class and id
  ("su042"); its channel is its peak recording channel; its
  waveform is its template on the peak channel, and its
  wfPeak the template's largest absolute value. With every
  channel's template (units.templateFull, readSortedUnits
  FullTemplates=true), its footprint is the recording channels
  (units.channelMap) whose template is at least
  FootprintFraction of the peak channel's peak to peak, the
  peak channel first; without it, just the peak channel.
```

</details>

##### EphysTraceViewer.zoomTime

```matlab
zoomTime(obj, f, anchor)
```

The view F times wider, ANCHOR (s; default the center) staying put.
