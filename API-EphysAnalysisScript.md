`EphysAnalysisScript` writes MATLAB scripts that reproduce an [analysis config](API-EphysAnalysisConfig)'s run, in the same two forms [`EphysPipelineScript`](API-EphysPipelineScript) writes for pipeline configs, plus one for a single previewed figure. It is a static class: nothing to construct. The analysis app's **File → Generate script** calls `compact` and `standalone`, and its Figures tab's **Export code** button calls `preview`.

**Source:** [`analysis/@EphysAnalysisScript/EphysAnalysisScript.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/%40EphysAnalysisScript/EphysAnalysisScript.m). Using the scripts is covered on [Analysis scripting](Analysis-Scripting#generated-scripts).

```matlab
txt = EphysAnalysisScript.compact(cfg, ConfigFile="D:\EPHYS\am.json", File="run_am.m");
txt = EphysAnalysisScript.standalone(cfg, File="run_am_standalone.m");
txt = EphysAnalysisScript.preview(cfg, "unit_card", Datasets="SUBJ-1/SUBJ-1_260916_110907", File="unit_card_preview.m");   % one figure, one observation
```

Each returns the script text and writes the file when `File=` is given.

<!-- toc -->
**Contents**

- [The forms](#the-forms)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## The forms

| | `compact` | `standalone` | `preview` |
| --- | --- | --- | --- |
| Shape | loads the saved JSON config, builds an [`EphysAnalysisRunner`](API-EphysAnalysisRunner), prints `plan()`, then `run()` | every setting written out as MATLAB literals: the datasets, then one fully resolved spec per enabled figure (`ref`, `window` and `selection` expanded from `Defaults`), the export and report options | one figure for one observation, as the Figures tab previews it: the dataset, the figure's spec, the observation, the data in the preview's epochs as plain variables (read at the config's downsampled rate and through its signal filter, when it sets them), then the compute and `renderFigure` into a figure window |
| Needs the config file | yes, keep it next to the script | no | no |
| Mentions the runner | yes | never | never |
| Calls | `EphysAnalysisRunner` | per dataset and figure, the calls the runner makes: `loadAnalysisSource`, `figureSkipReason`, `figureObservations`, then per observation `figureCompute`, `newExportFigure`, `renderFigure`, `exportFigure`, `reportImage` / `reportPdfPage`, and the report entry with `figureCaption`; figures with a shared (`"batch"`) y range are measured first, probe figures are one page per dataset, and a "Session figures" block follows ([API: Analysis functions](API-Analysis-Functions)) | `figureCompute` (`figureSessionCompute` or `figureProbeCompute` for those figures) and `renderFigure` |

Because the standalone script never uses the runner, it documents exactly what a run does, and it draws the same figures.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysAnalysisScript:NoConfigFile` | `compact` was called without `ConfigFile=` on a config that has never been saved |
| `EphysAnalysisScript:NoFigure` | `preview` with an id the config has no figure of |
| `EphysAnalysisScript:NoDataset` | `preview` without `Datasets=` |

`EphysPipelineScript:CannotWrite` and `EphysPipelineScript:Literal` can also surface, from the helpers shared with the pipeline's scripts.

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [analysis/@EphysAnalysisScript/EphysAnalysisScript.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisScript/EphysAnalysisScript.m)

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysAnalysisScript()`](#ephysanalysisscriptephysanalysisscript) | Generate MATLAB scripts that reproduce an analysis config's run. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`txt = compact(cfg, opts)`](#ephysanalysisscriptcompact) | Script that loads the config JSON and drives EphysAnalysisRunner. |
| [`txt = preview(cfg, id, opts)`](#ephysanalysisscriptpreview) | Script that draws one figure for one observation, as the analysis app's preview does. |
| [`txt = standalone(cfg, opts)`](#ephysanalysisscriptstandalone) | Script with every setting written out; no config file, no runner. |
| [`write(file, txt)`](#ephysanalysisscriptwrite) | Write script text to FILE (creating the folder). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `L = chunkedLiteral(name, txt)` | private, Static | NAME = one long string, written as short pieces joined. |
| `L = dataLines(spec, across, S)` | private, Static | The preview script's data section: the dataset's events, trials and spike trains, each cut into the figure's epochs. |
| `L = figureLines(id, k, doExport, doReport, withImages, withPages, batch)` | private, Static | One figure on one dataset, a page per observation, as EphysAnalysisRunner.runDataset draws it. |
| `test = observationTest(obs, across)` | private, Static | The condition on obsT that finds the observation OBS again: its unit id, column or kind, and trial group. |
| `L = probeFigureLines(id, k, doExport, doReport, withImages, withPages)` | private, Static | One probe figure on one dataset, one page of tiles, as EphysAnalysisRunner.runDataset draws it. |
| `L = reportLines(folderExpr, nameExpr, perDataset)` | private, Static | Write the report as the runner does (html / pdf / both). |
| `B = sessionFigureLines(cfg, id, j, withImages, withPages)` | private, Static | One session figure across the datasets, as EphysAnalysisRunner.runSessionFigure draws it. |
| `L = sessionLines(cfg, sfids, withImages, withPages)` | private, Static | The "Session figures" block: each session figure across the datasets, as EphysAnalysisRunner.run makes it. |

#### Method details

##### EphysAnalysisScript.EphysAnalysisScript

```matlab
obj = EphysAnalysisScript()
```

Generate MATLAB scripts that reproduce an analysis config's run.

Source: [analysis/@EphysAnalysisScript/EphysAnalysisScript.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/@EphysAnalysisScript/EphysAnalysisScript.m)

<details><summary>Help text</summary>

```text
  Two forms, as EphysPipelineScript writes for pipeline configs:
    compact(cfg, ConfigFile=)   a short script that loads the saved JSON
                                config and runs EphysAnalysisRunner:
                                plan, then run. Keep the config next to it.
    standalone(cfg)             every setting written out as MATLAB
                                literals: the datasets, one fully
                                resolved spec per enabled figure
                                (fspec<k>, figureFor written out: ref,
                                window and selection expanded), then
                                per dataset and figure the calls the
                                runner makes -- loadAnalysisSource,
                                figureSkipReason, figureObservations
                                and, a page per observation,
                                figureCompute, newExportFigure,
                                renderFigure, exportFigure
                                (figureOutputName), reportImage and
                                reportPdfPage, the report entry with
                                figureCaption. A figure with a
                                panel of yLimMode "batch" is measured
                                first over every dataset
                                (figureYExtents, figureBatchYLim:
                                batchYLim<k>) and drawn at that range
                                (renderFigure BatchYLim=), a session
                                figure over its observations, as the
                                runner does; a probe figure is one
                                page per dataset (figureProbeTiles,
                                figureProbeCompute, newExportFigure,
                                renderFigure). After the datasets, a
                                "Session figures" block per enabled
                                session figure (sfspec<j>):
                                sessionTable, a source per session,
                                figureSessionSkipReason, then per
                                matched observation
                                figureSessionCompute, the figures into
                                Export.SessionsFolder, the "Across
                                sessions" report section and, with
                                Export.Data.Enabled, the data file
                                (writeAnalysisData). It never uses
                                EphysAnalysisRunner, so it documents
                                exactly what a run does.
    preview(cfg, id, Datasets=)  one figure for one observation, as the
                                analysis app's Figures-tab preview draws
                                it (its Export code button): the
                                dataset, the figure's spec written out,
                                the observation, the data in the
                                preview's epochs as plain variables
                                (every event and spike train, the
                                trials, figureEpochs, epochSpikes,
                                epochEvents), then figureCompute (or
                                figureSessionCompute; a probe figure's
                                figureProbeCompute, every tile) and
                                renderFigure into a figure window.
  Each returns the script text; pass File= to write it.

  See also EphysAnalysisConfig, EphysAnalysisRunner, EphysPipelineScript.
```

</details>

##### EphysAnalysisScript.compact

```matlab
txt = compact(cfg, opts)
```

Script that loads the config JSON and drives EphysAnalysisRunner.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysAnalysisConfig` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ConfigFile` | `(1,1) string` | `""` |  |
| `File` | `(1,1) string` | `""` |  |

##### EphysAnalysisScript.preview

```matlab
txt = preview(cfg, id, opts)
```

Script that draws one figure for one observation, as the analysis app's preview does.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysAnalysisConfig` | *(required)* |  |
| `id` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) string` | `string.empty(1, 0)` |  |
| `Observation` |  | `[]` |  |
| `Entry` | `(1,1) string` | `""` |  |
| `Design` | `(1,1) string` | `""` |  |
| `Size` | `(1,2) double` | `[900 600]` | `mustBePositive` |
| `File` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  TXT = EphysAnalysisScript.preview(CFG, ID, Datasets=KEY,
  Observation=OBS) for the figure ID of CFG makes the preview's
  calls (refreshFigurePreview) without the runner or the app:
  the dataset KEY (as the runner keys it: the root-relative key
  in project mode, the output folder in folders mode),
  loadAnalysisSource, the figure's spec (figureFor, enabled set,
  written out), figureSkipReason, figureObservations and the row
  OBS is (found again by its unit id, column or kind, and its
  trial group; [] = the first row), then the data in the
  figure's epochs as plain variables (dataLines): every event
  line (events, lineNames), the trials, the artifact periods,
  every spike train of the figure's source (spikes, units;
  units.observed: those the figure is drawn for), the epochs
  and trial groups the preview draws (E, G: figureEpochs, every
  group), each unit's spikes in each epoch (spikesIn:
  epochSpikes), each line's onsets and offsets in each epoch
  (onsets, offsets: epochEvents) and, for a figure of channels,
  its signal cut into the epochs (signalIn, signalTime,
  channels, fs; at the rate its layers read it, when the
  config's Source.Downsample brings that signal lower:
  selectChannels' Rate; through the config's
  Source.SignalFilter for that signal, when one is on:
  selectChannels' Filter, the filter written out), then figureCompute and renderFigure into a
  figure() window of Size= px in the design Design= ("" = the
  user's design when the script runs).
  A figure across sessions (sessions.enabled) is drawn over the
  datasets KEY (several): their sessionTable, a source each,
  figureSessionObservations and the row labeled as OBS, the data
  of each session as data(j) (the variables above, without
  units.observed), figureSessionCompute, and the figure of its result labeled
  Entry= ("" = the first: one per subject or trial group).
  A probe figure (probe.enabled) draws every tile: the tiles
  (figureProbeTiles, as obsT; OBS is not used), the data as
  above, then figureProbeCompute and renderFigure (which
  draws it with renderProbeFigure).
  Errors: EphysAnalysisScript:NoFigure, EphysAnalysisScript:NoDataset.
```

</details>

##### EphysAnalysisScript.standalone

```matlab
txt = standalone(cfg, opts)
```

Script with every setting written out; no config file, no runner.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysAnalysisConfig` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |

##### EphysAnalysisScript.write

```matlab
write(file, txt)
```

Write script text to FILE (creating the folder).
