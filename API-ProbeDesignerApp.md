`ProbeDesignerApp` is a small handle-class window for building a Kilosort4 probe `.json`: fetch a manufactured probe from the [probeinterface library](https://github.com/SpikeInterface/probeinterface_library) or generate a standard geometry, wire each contact to an amplifier channel, and save the map into the app's probe folder.

probeinterface is only the front door. The designer shells out to [`probe_tool.py`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#probe_toolpy) and writes a **plain Kilosort4 probe `.json`**, so nothing downstream depends on probeinterface.

The user-facing walkthrough is on the [Probe tab](Probe-Tab#the-probe-designer) page. To map sites through a probe package and headstage instead of wiring them by hand, use the [channel mapper](API-ChannelMapperApp).

**Source:** [`pipeline/ProbeDesignerApp.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ProbeDesignerApp.m)

<!-- toc -->
**Contents**

- [Opening it](#opening-it)
- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Reference](#reference)

<!-- /toc -->

## Opening it

```matlab
app = EphysPipelineApp;
ProbeDesignerApp(app)              % normally: Probe tab -> "Design probe (probeinterface)..."
ProbeDesignerApp(app, nChanHint)   % nChanHint only adds a note when the contact count differs
```

| Argument | Used for |
| --- | --- |
| `app` | the parent [`EphysPipelineApp`](API-EphysPipelineApp): its `runProbeTool` (Python and conda from the Sorting tab), its probe folder (`ProbeFolderField` / `defaultProbeFolder()`) and `refreshProbeList()` after a save |
| `nChanHint` | optional; the active dataset's channel count, used only for a soft warning |

The window is an ordinary `uifigure` (not modal), fixed at 900×640 and not resizable. `obj.Fig` is public; the workflow methods are private, so headless code drives it through its controls' callbacks.

## What it does

1. **Source**: *From probeinterface library* (`list-library`, then `get-library`) or *Generate geometry* (`generate` with a spec built from the fields).
2. **Wiring**: a table of contacts with x, y, shank and **Device ch**, the **1-based** amplifier channel each contact is wired to. It starts from the fetched or generated probe's channel indices. Presets: **Identity**, **Reverse**, **Load map...** (a `.csv`/`.txt` with one value per contact, a JSON array, or a JSON with a 0-based `chanMap`).
3. **Save to probe folder** converts the wiring back to 0-based and writes, with `writeProbeMap` (every site array as a list, in the shape Kilosort4 reads):

```json
{ "notes": "...", "chanMap": [...], "xc": [...], "yc": [...], "kcoords": [...],
  "n_chan": "max(source n_chan, number of contacts, max(chanMap)+1)" }
```

Before writing it checks: an existing file prompts to overwrite; wiring that is not a positive whole number blocks the save; duplicate device channels prompt *Save anyway* / *Cancel*. Afterwards it calls `app.refreshProbeList()` and closes. **Cancel** writes nothing.

The file name comes from **Name**: every character other than letters, digits, `_`, `-` and `.` becomes `_`, and a trailing `.json` is dropped. The name field is filled in from the probe only while you have not typed one.

## Requirements

- A Python executable on the [Sorting tab](Sorting-Tab) pointing at an environment with probeinterface (the `kilosort` environment has it).
- Internet access the first time a library probe is fetched; probeinterface caches it afterwards.

Library and generate results are written to temporary files, which the designer does not delete.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/ProbeDesignerApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ProbeDesignerApp.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `App` |  |  | parent EphysPipelineApp |
| `NChanHint` | `(1,1) double` = `NaN` |  |  |
| `Fig` |  |  |  |
| `SourceDrop` |  |  | Source selection |
| `LibPanel` |  |  |  |
| `GenPanel` |  |  |  |
| `ManufacturerDrop` |  |  |  |
| `ProbeDrop` |  |  |  |
| `LoadListButton` |  |  |  |
| `FetchButton` |  |  |  |
| `GenTypeDrop` |  |  |  |
| `LinPanel` |  |  |  |
| `McPanel` |  |  |  |
| `TetPanel` |  |  |  |
| `NumElecField` |  |  |  |
| `YpitchLinField` |  |  |  |
| `NumColsField` |  |  |  |
| `NumPerColField` |  |  |  |
| `XpitchField` |  |  |  |
| `YpitchColField` |  |  |  |
| `TetRadiusField` |  |  |  |
| `BuildButton` |  |  |  |
| `PreviewAxes` |  |  | Preview + wiring |
| `WiringTable` |  |  |  |
| `IdentityButton` |  |  |  |
| `ReverseButton` |  |  |  |
| `LoadMapButton` |  |  |  |
| `LabelChk` |  |  |  |
| `NameField` |  |  | Meta + actions |
| `NotesField` |  |  |  |
| `StatusLabel` |  |  |  |
| `SaveButton` |  |  |  |
| `CancelButton` |  |  |  |
| `LibList` | = `struct('manufacturer', {}, 'probes', {})` |  | Cached library listing (struct array: manufacturer, probes) |
| `Built` | = `struct('xc', [], 'yc', [], 'kcoords', [], 'n_chan', 0, 'n', 0)` |  | Geometry from the last Fetch/Build (contact order) |
| `Wiring` | `double` = `[]` |  | 1-based device channel per contact |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = ProbeDesignerApp(app, nChanHint)`](#probedesignerappprobedesignerapp) | Guided probeinterface front-end for building KS4 probe .json. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `applyPreset(obj, kind)` | private |  |
| `build(obj)` | private |  |
| `fillWiringTable(obj)` | private |  |
| `loadBuilt(obj, d, statusMsg)` | private |  |
| `onBuild(obj)` | private |  |
| `onCancel(obj)` | private |  |
| `onFetch(obj)` | private |  |
| `onGenTypeChanged(obj)` | private |  |
| `onLoadList(obj)` | private |  |
| `onLoadMap(obj)` | private |  |
| `onManufacturerChanged(obj)` | private |  |
| `onSave(obj)` | private |  |
| `onSourceChanged(obj)` | private |  |
| `onWiringEdited(obj, evt)` | private |  |
| `renderPreview(obj)` | private |  |
| `setStatus(obj, msg, isError)` | private |  |

#### Method details

##### ProbeDesignerApp.ProbeDesignerApp

```matlab
obj = ProbeDesignerApp(app, nChanHint)
```

Guided probeinterface front-end for building KS4 probe .json.

Source: [pipeline/ProbeDesignerApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ProbeDesignerApp.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `nChanHint` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  ProbeDesignerApp(APP) opens a modal designer that lets the user pick a
  manufactured probe from the probeinterface library or generate a standard
  geometry (linear / multi-column / tetrode), wire its contacts to Intan
  amplifier channels, and Save the result as a Kilosort4 probe .json in the
  app's probe folder. probeinterface is driven through APP.runProbeTool
  (probe_tool.py in the sorting conda env); the app itself only ever sees the
  plain KS4 JSON this designer writes, so the whole downstream pipeline is
  unchanged.

  APP is the parent EphysPipelineApp (supplies the Python/conda config via
  runProbeTool, the target probe folder via ProbeFolderField, and
  refreshProbeList on save). Optional NChanHint is the selected dataset's
  channel count, used only for a soft channel-count warning.

  See also EphysPipelineApp.onDesignProbe, EphysPipelineApp.runProbeTool.
```

</details>
