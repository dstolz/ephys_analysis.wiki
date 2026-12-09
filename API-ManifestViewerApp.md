`ManifestViewerApp` is a window that shows **one dataset manifest** (`<Name>_manifest.json`, the dataset's state that is not in the config: probe, exclusions, artifact periods, the sorted-output and behavior associations, the trial pairing, the tags and the variables; schema in [File formats](File-Formats#dataset-manifest)), with its paths checked on disk. It only reads the manifest; its **Rewrite** button writes the file again from the dataset's current state. Open it from the pipeline app's **Dataset → View manifest...** (the active dataset) or the Project tab's **Tools** panel, or from a script:

```matlab
ManifestViewerApp(ds)                                  % an EphysDataset
ManifestViewerApp("D:\EPHYS\subj1_260101_120000")      % a folder: its newest *_manifest.json
ManifestViewerApp(ds, DefaultProbeFile=cfg.Probe.DefaultProbeFile)
T = ManifestViewerApp.summaryRows(readJsonFile(file)); % the Summary table, no window
v = ManifestViewerApp(ds);
v.saveFlowChart("flow.html");                         % the Flow chart tab as a page, no dialog
v.checkDatabase();                                     % the Database tab asks the lab database
```

![The manifest viewer, Summary tab](images/manifest-viewer.png)

`DefaultProbeFile=` names the probe a dataset without one of its own is used with, as `EphysPipeline.probeFor` resolves it; the default is used, never assigned, so the manifest's `probe.file` stays empty. The tabs and buttons are described in [documentation/ManifestViewerApp.md](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ManifestViewerApp.md). The **Variables** tab shows the dataset's [variables](API-DatasetVariables) and when each was created, changed or removed, and by whom; it only reads them, as the rest of the window does. The **Database** tab shows where the dataset's records stand in the [lab database](Lab-Database#where-a-dataset-stands): `v.checkDatabase()` (**Check the database**) asks the database about them, and `v.showLineage()` (**Lineage of the file...**) shows what the file selected in its Files table was made from. `v.load(src)` shows another manifest in the same window, and `v.rewrite()` is **Rewrite** without the question.

**Source:** [`pipeline/ManifestViewerApp.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ManifestViewerApp.m)

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/ManifestViewerApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ManifestViewerApp.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [ManifestViewerApp.ManifestViewerApp](#manifestviewerappmanifestviewerapp)
  - [ManifestViewerApp.checkDatabase](#manifestviewerappcheckdatabase)
  - [ManifestViewerApp.delete](#manifestviewerappdelete)
  - [ManifestViewerApp.hereText](#manifestviewerappheretext)
  - [ManifestViewerApp.load](#manifestviewerappload)
  - [ManifestViewerApp.reload](#manifestviewerappreload)
  - [ManifestViewerApp.resolveFile](#manifestviewerappresolvefile)
  - [ManifestViewerApp.rewrite](#manifestviewerapprewrite)
  - [ManifestViewerApp.saveFlowChart](#manifestviewerappsaveflowchart)
  - [ManifestViewerApp.showLineage](#manifestviewerappshowlineage)
  - [ManifestViewerApp.summaryRows](#manifestviewerappsummaryrows)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `File` | `string` = `""` | SetAccess=private | manifest shown ("" before one is loaded) |
| `Manifest` | = `[]` | SetAccess=private | decoded JSON ([] when it did not parse) |
| `Dataset` | = `EphysDataset.empty` | SetAccess=private | source dataset, when opened from one |
| `DefaultProbeFile` | `string` = `""` | SetAccess=private | probe used by a dataset without its own ("" = none) |
| `Rows` | `table` = `table()` | SetAccess=private | the Summary table (summaryRows) |
| `FlowLevel` | `string` = `"outputs"` | SetAccess=private | the Flow chart's level of detail, as last picked |
| `FlowDirection` | `string` = `"vertical"` | SetAccess=private | and its direction ("vertical" or "horizontal") |
| `Fig` |  | Hidden |  |
| `PathField` |  | Hidden |  |
| `OpenButton` |  | Hidden |  |
| `ReloadButton` |  | Hidden |  |
| `FolderButton` |  | Hidden |  |
| `RewriteButton` |  | Hidden |  |
| `Tabs` |  | Hidden |  |
| `SummaryTable` |  | Hidden |  |
| `FlowTab` |  | Hidden |  |
| `FlowHTML` |  | Hidden |  |
| `FlowSaveButton` |  | Hidden |  |
| `FlowOpenButton` |  | Hidden |  |
| `FlowHideCheckBox` |  | Hidden |  |
| `FlowSummaryLabel` |  | Hidden |  |
| `FlowStale` | `logical` = `true` | Hidden | the chart does not show obj.Manifest yet |
| `VariablesTab` |  | Hidden |  |
| `VariablesTable` |  | Hidden | the variables now: Label, Name, Value, Units, Description, Created, Updated |
| `VariableHistoryTable` |  | Hidden | every change: Time, Change, Variable, What changed, User (never a value) |
| `VariablesNote` |  | Hidden | "3 variables, 7 changes" (or why there are none) |
| `DatabaseTab` |  | Hidden |  |
| `DbStateLabel` |  | Hidden | the session (its file) and what the database was last asked |
| `DbStepsTable` |  | Hidden | Step, Event, Written, Here, In the database |
| `DbFilesTable` |  | Hidden | File, Size, SHA-256, Here, In the database, Verified |
| `DbOutboxTable` |  | Hidden | State, Captured, What, Note: the dataset's records in the outbox |
| `DbCheckButton` |  | Hidden |  |
| `DbLineageButton` |  | Hidden |  |
| `DbFileIds` | `string` = `strings(0, 1)` | Hidden | the artifact id of each Files row |
| `TimeAxes` |  | Hidden |  |
| `ProbeAxes` |  | Hidden |  |
| `Tree` |  | Hidden |  |
| `JsonArea` |  | Hidden |  |
| `StatusLabel` |  | Hidden |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = ManifestViewerApp(src, opts)`](#manifestviewerappmanifestviewerapp) | Read-only viewer for a dataset's &lt;Name&gt;_manifest.json. |

#### Public methods

| Method | Description |
| --- | --- |
| [`ok = checkDatabase(obj)`](#manifestviewerappcheckdatabase) | Ask the lab database about the Steps and the Files (OK false when it does not answer). |
| [`delete(obj)`](#manifestviewerappdelete) |  |
| [`load(obj, src)`](#manifestviewerappload) | Show the manifest of an EphysDataset, a .json file or a folder. |
| [`reload(obj)`](#manifestviewerappreload) | Re-read the manifest from disk. |
| [`tf = rewrite(obj)`](#manifestviewerapprewrite) | Write the manifest again from obj.Dataset (writeManifest) and reload. |
| [`saveFlowChart(obj, file)`](#manifestviewerappsaveflowchart) | Write the Flow chart as a standalone .html file, its levels included. |
| [`txt = showLineage(obj)`](#manifestviewerappshowlineage) | What the selected file was made from (the database's lineage, "up"), in a window. |

#### Static methods

| Method | Description |
| --- | --- |
| [`t = hereText(id)`](#manifestviewerappheretext) | Where record ID stands in this computer's outbox, in words. |
| [`[file, note] = resolveFile(src)`](#manifestviewerappresolvefile) | The manifest file for a .json path or a folder. |
| [`T = summaryRows(m, opts)`](#manifestviewerappsummaryrows) | The Summary table of a decoded manifest struct. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `build(obj)` | private |  |
| `[html, summary] = flowHTML(obj)` | private | The Flow chart's page, opening on the level and direction last picked. |
| `onFlowEvent(obj, evt)` | private | The page tells what was picked, to open on it when redrawn. |
| `onFlowHideChanged(obj)` | private |  |
| `onOpen(obj)` | private |  |
| `onOpenFlowChart(obj)` | private |  |
| `onOpenFolder(obj)` | private |  |
| `onRewrite(obj)` | private | The file is replaced by the dataset's in-memory state, which a |
| `onRewriteAnswer(obj, e)` | private |  |
| `onSaveFlowChart(obj)` | private |  |
| `refreshFlowChart(obj)` | private | Draw the chart if it is out of date and its tab is shown. |
| `renderDatabase(obj, m)` | private | The Database tab from the manifest and this computer's outbox (the database is asked on Check). |
| `renderProbe(obj, m)` | private | The dataset's own probe, else the default it is used with |
| `renderSummary(obj)` | private |  |
| `renderTimeline(obj, m)` | private |  |
| `renderTree(obj, m)` | private |  |
| `renderVariables(obj, m)` | private | The Variables tab: the variables now, their history, the plot's choices. |
| `setStatus(obj, msg)` | private |  |
| `show(obj, note)` | private | Read obj.File and fill every tab. |

#### Method details

##### ManifestViewerApp.ManifestViewerApp

```matlab
obj = ManifestViewerApp(src, opts)
```

Read-only viewer for a dataset's &lt;Name&gt;_manifest.json.

Source: [pipeline/ManifestViewerApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ManifestViewerApp.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `src` |  | `[]` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `DefaultProbeFile` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  ManifestViewerApp(SRC) opens a window showing one dataset manifest
  (schema in documentation/file-formats.md, "Dataset manifest"). SRC is an
  EphysDataset, a manifest .json file, or a recording folder that holds a
  *_manifest.json (the newest one when there are several). With no
  argument a file dialog asks for the file.

  ManifestViewerApp(SRC, DefaultProbeFile=F) names the probe a dataset
  without one of its own is used with (the pipeline config's
  Probe.DefaultProbeFile, as EphysPipeline.probeFor): the Summary names
  it and the probe plot draws it.

  Tabs:
    Summary           every field by section, with a live check of each
                      path it names (still on disk? and was it when the
                      file was written?), probe vs recording channel
                      counts, excluded and reference-excluded channels and
                      artifact periods out of range, the trial pairing
                      status, when the behavior session started
                      relative to the recording, and how each output was
                      made (Processing: per record its file, run, the
                      common reference applied, a sort referenced twice,
                      and every option it was made with)
    Variables         the dataset's variables as they are now (label,
                      name, value, units, description, when made and
                      last changed) and when each was created,
                      updated, renamed or removed, and by whom (only
                      the latest values are kept). Read-only: the apps' Variables...
                      dialogs and writeManifestVariables change them
    Flow chart        how the outputs were made, as a flow chart with four
                      levels of detail, from the major steps to each
                      parameter's value, from top to bottom or from left
                      to right (PipelineDiagram.manifest). Drawn when the
                      tab is first shown. Save as HTML... and
                      Open in Browser write it out, its levels included;
                      V.saveFlowChart(FILE) does so without a dialog.
    Timeline & probe  the recording span with its manual artifact periods
                      (and the behavior start), and the probe geometry
                      with the excluded and reference-excluded channels
                      marked
    Tree              the decoded JSON as an expandable tree
    JSON              the file's text

  Reload re-reads the file. Rewrite (only when opened from an
  EphysDataset) asks, then calls ds.writeManifest() and reloads;
  V.rewrite() does the same without asking. The viewer never edits the
  manifest itself.

  V = ManifestViewerApp(SRC) returns the viewer; V.load(SRC) shows another
  manifest in the same window. ManifestViewerApp.summaryRows(M) returns the
  Summary table of a decoded manifest (Section, Field, Value, Check,
  Level; Level is "", "ok", "warn" or "missing"), and takes
  DefaultProbeFile= too.

  See also EphysDataset.writeManifest, EphysDataset.applyManifest,
  EphysPipelineApp.onViewManifest, PipelineDiagram.manifest.
```

</details>

##### ManifestViewerApp.checkDatabase

```matlab
ok = checkDatabase(obj)
```

Ask the lab database about the Steps and the Files (OK false when it does not answer).

##### ManifestViewerApp.delete

```matlab
delete(obj)
```

##### ManifestViewerApp.hereText

```matlab
t = hereText(id)
```

Where record ID stands in this computer's outbox, in words.

##### ManifestViewerApp.load

```matlab
load(obj, src)
```

Show the manifest of an EphysDataset, a .json file or a folder.

##### ManifestViewerApp.reload

```matlab
reload(obj)
```

Re-read the manifest from disk.

##### ManifestViewerApp.resolveFile

```matlab
[file, note] = resolveFile(src)
```

The manifest file for a .json path or a folder.

##### ManifestViewerApp.rewrite

```matlab
tf = rewrite(obj)
```

Write the manifest again from obj.Dataset (writeManifest) and reload.

<details><summary>Help text</summary>

```text
  TF is false when there is no dataset or nothing was written:
  writeManifest keeps a manifest it cannot read (not JSON, an
  unknown schema) and writes none without the dataset's folder.
  The status line then says why.
```

</details>

##### ManifestViewerApp.saveFlowChart

```matlab
saveFlowChart(obj, file)
```

Write the Flow chart as a standalone .html file, its levels included.

##### ManifestViewerApp.showLineage

```matlab
txt = showLineage(obj)
```

What the selected file was made from (the database's lineage, "up"), in a window.

##### ManifestViewerApp.summaryRows

```matlab
T = summaryRows(m, opts)
```

The Summary table of a decoded manifest struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `m` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `DefaultProbeFile` | `(1,1) string` | `""` |  |
