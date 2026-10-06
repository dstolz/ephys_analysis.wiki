`EphysAnalysisScript` writes MATLAB scripts that reproduce an [analysis config](API-EphysAnalysisConfig)'s run, in the same two forms [`EphysPipelineScript`](API-EphysPipelineScript) writes for pipeline configs. It is a static class: nothing to construct. The analysis app's **File → Generate script** calls it.

**Source:** [`analysis/@EphysAnalysisScript/EphysAnalysisScript.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/%40EphysAnalysisScript/EphysAnalysisScript.m). Using the scripts is covered on [Analysis scripting](Analysis-Scripting).

```matlab
txt = EphysAnalysisScript.compact(cfg, ConfigFile="D:\EPHYS\am.json", File="run_am.m");
txt = EphysAnalysisScript.standalone(cfg, File="run_am_standalone.m");
```

Both return the script text and write the file when `File=` is given.

## The two forms

| | `compact` | `standalone` |
| --- | --- | --- |
| Shape | loads the saved JSON config, builds an [`EphysAnalysisRunner`](API-EphysAnalysisRunner), prints `plan()`, then `run()` | every setting written out as MATLAB literals: the datasets, then one fully resolved spec per plot (`ref`, `window` and `selection` expanded from `Defaults`), the export and report options |
| Needs the config file | yes, keep it next to the script | no |
| Mentions the runner | yes | never |
| Calls | `EphysAnalysisRunner` | per dataset and plot, the calls the runner makes: `loadAnalysisSource`, `epochTable`, `selectUnits` / `selectChannels`, `spikePSTH` / `evokedPotential` / `firingRate` / `tuningCurve` / `unitCorrelation` / `unitSummary` + `probeMapValues` (and `unitWaveforms` for a plot that shows them), then per page `newExportFigure`, `renderPlot`, `exportFigure`, `reportImage` / `reportPdfPage`, and the report calls ([API: Analysis functions](API-Analysis-Functions)) |

Because the standalone script never uses the runner, it documents exactly what a run does. The test suite runs both scripts into separate roots, checks they pass `checkcode`, and compares the figures they write pixel for pixel.

Literals are rendered with `EphysPipelineScript.literal` / `structLiteral` (struct arrays too, such as a plot's remembered `aesthetics` rules), and `write(file, txt)` delegates to `EphysPipelineScript.write`.

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysAnalysisScript:NoConfigFile` | `compact` was called without `ConfigFile=` on a config that has never been saved |

`EphysPipelineScript:CannotWrite` and `EphysPipelineScript:Literal` can also surface, from the shared helpers.

Tested by [`test_EphysAnalysisRunner.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/test_EphysAnalysisRunner.m) (script equivalence); see [Testing](Testing).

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
| [`txt = standalone(cfg, opts)`](#ephysanalysisscriptstandalone) | Script with every setting written out; no config file, no runner. |
| [`write(file, txt)`](#ephysanalysisscriptwrite) | Write script text to FILE (creating the folder). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `L = chunkedLiteral(name, txt)` | private, Static | NAME = one long string, written as short pieces joined. |
| `L = computeLines(spec)` | private, Static | The compute calls of one plot, as EphysAnalysisRunner.computePlot makes them. |
| `L = pageLines(withImages, withPages)` | private, Static | The export loop of one plot, a page at a time, as EphysAnalysisRunner.runDataset draws it. |
| `L = reportLines(folderExpr, nameExpr, perDataset)` | private, Static | Write the report as the runner does (html / pdf / both). |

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
                                resolved spec per plot (ref, window and
                                selection expanded), then per dataset
                                and plot the calls the runner makes --
                                loadAnalysisSource, epochTable,
                                selectUnits / selectChannels, spikePSTH
                                / evokedPotential / firingRate /
                                tuningCurve / unitCorrelation / unitSummary +
                                probeMapValues (and unitWaveforms for
                                the waveform boxes), then a page at a time
                                newExportFigure, renderPlot,
                                exportFigure, reportImage and
                                reportPdfPage, the report calls. It
                                never uses EphysAnalysisRunner,
                                so it documents exactly what a run does.
  Both return the script text; pass File= to write it.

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
