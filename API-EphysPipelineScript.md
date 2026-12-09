`EphysPipelineScript` writes MATLAB scripts that reproduce a config's run. It is a static class: nothing to construct. The GUI's **File → Generate script** calls it, and each pipeline run saves the standalone form in the project root (`Project.SaveScript`, [`EphysPipeline.writeScript`](API-EphysPipeline#provenance-run-records-and-the-saved-script)).

**Source:** [`pipeline/@EphysPipelineScript/EphysPipelineScript.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysPipelineScript/EphysPipelineScript.m)

```matlab
txt = EphysPipelineScript.compact(cfg, ConfigFile="D:\EPHYS\pipeline.json", File="run_1255.m");
txt = EphysPipelineScript.standalone(cfg, File="run_1255_standalone.m");
txt = EphysPipelineScript.standalone(cfg, Note=["Saved for the 2026-10 batch."]);   % comment lines in the header
```

Both return the script text and write the file when `File=` is given. `standalone(cfg, Note=)` adds its lines as comments after the header's "Generated" line; a pipeline run's saved script names the run there.

<!-- toc -->
**Contents**

- [The two forms](#the-two-forms)
- [Helpers](#helpers)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## The two forms

| | `compact` | `standalone` |
| --- | --- | --- |
| Shape | loads the JSON config, builds an `EphysPipeline`, calls `checkRun()` (`run()`'s checks: a config error or a blocking plan row stops the script) and prints the plan, then one `pipe.<step>()` call per step | every parameter written out as MATLAB literals, in `%%` sections |
| Disabled steps | written commented out | written inside `if false ... end` (`% set to true to run this step`) |
| Needs the config file | yes, keep it next to the script | no; the config JSON is embedded in the header comment |
| Mentions the runner | yes | never builds it (`EphysPipeline(`, `EphysPipelineConfig.load(` and `pipe.` are all absent); with `Probe.AutoAssign` and probe rules it calls the static `EphysPipeline.assignProbeRules` |
| Calls | pipeline step methods | `EphysProject` (with `Recursive` and the `Acquisition` section as a `readerOptions` literal passed as `ReaderOptions`) + `refresh` and `unitIdentities`, then `EphysDataset` methods directly: `artifactIntervals`, `runKilosort` (+ `launchSorting` and `waitForSortingSlot` for background runs), `toMat`, `spikesToMat`, `readSortedUnits` / `unitQuality`, `exportNWB` (when `Export.Formats` has it), `pairTrials` / `autoApproveTrialPairing` / `setTrialPairing` / `behaviorToMat`, and the Epsych2 functions; the Analysis step's config written out as its JSON and run with an `EphysAnalysisRunner`; the Transfer as an `OutputTransfer` once every step is done |
| Override hints | output root, selection, execution mode and the background runs at once, as comments | the literals themselves |

Each step of the standalone form does what the runner's does: the behavior step pairs and approves trials as `checkBehavior` does (a TDT block's epoc trials included), the default probe is used without being assigned (unless `WriteDefaultToManifest`), for sorting and to place the derived signals' bad channels, and each dataset's export inputs are read once (only the extract files of `Export.Signals`) and passed to the export with their `Sources`. The runner's cache of artifact detections and its plan checks are left out.

Both produce the same output files for the same config: `_spikes.mat`, `_behavior.mat` and the dry run's `settings.json` match (timestamps and paths aside).

The standalone form still calls `EphysPipelineConfig`'s **option builders** (`signalOptions`, `spikeChannels`, `exportOptions`) to turn settings into method options, so it is not free of the config class, only of the runner. The other settings (`artifactConfig`, `trialConfig`, `parallelOptions`, `detectOptions`, `ks4Settings`) are written out as struct literals.

## Helpers

| Static | Does |
| --- | --- |
| `literal(v)` | renders strings, string lists, numbers (`Inf`, `NaN`, `[]`), logicals, cell arrays and structs (empty struct arrays keep their fields) so that `eval(literal(v))` reproduces `v` |
| `structLiteral(name, s)` | the same for a whole struct, as assignment lines (nested scalar structs field by field) |
| `write(file, txt)` | writes a script file, creating its folder (not atomic) |

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysPipelineScript:NoConfigFile` | `compact` was called without `ConfigFile=` on a config that has never been saved |
| `EphysPipelineScript:CannotWrite` | the file could not be written |
| `EphysPipelineScript:Literal` | a value cannot be rendered as a literal |

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/@EphysPipelineScript/EphysPipelineScript.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineScript/EphysPipelineScript.m)

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysPipelineScript()`](#ephyspipelinescriptephyspipelinescript) | Generate MATLAB scripts that reproduce a config's run. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`txt = compact(cfg, opts)`](#ephyspipelinescriptcompact) | Script that loads the config JSON and drives EphysPipeline. |
| [`s = literal(v)`](#ephyspipelinescriptliteral) | MATLAB source text that evaluates back to V. |
| [`txt = standalone(cfg, opts)`](#ephyspipelinescriptstandalone) | Script with every parameter written out; no config file needed. |
| [`L = structLiteral(name, s)`](#ephyspipelinescriptstructliteral) | Lines "name = struct(); name.field = ...;" for a struct. |
| [`write(file, txt)`](#ephyspipelinescriptwrite) | Write script text to FILE (creating the folder). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `L = analysisLines(cfg)` | private, Static | The standalone script's Analysis step. |
| `s = inlineStruct(v)` | private, Static |  |
| `e = outDirExpr(setting)` | private, Static | Expression for a step's output folder for dataset d. |
| `L = stepFooter(enabled)` | private, Static |  |
| `L = stepHeader(title, enabled)` | private, Static |  |
| `L = transferLines(cfg, sigFilesExpr)` | private, Static | The standalone script's copy of the outputs (Transfer section). |

#### Method details

##### EphysPipelineScript.EphysPipelineScript

```matlab
obj = EphysPipelineScript()
```

Generate MATLAB scripts that reproduce a config's run.

Source: [pipeline/@EphysPipelineScript/EphysPipelineScript.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysPipelineScript/EphysPipelineScript.m)

<details><summary>Help text</summary>

```text
  Two forms:
    compact(cfg, ConfigFile=)   a short script that loads the JSON config,
                                makes run()'s checks (checkRun: config
                                errors and blocking plan rows stop it)
                                and calls one EphysPipeline method per
                                step (disabled steps are written out
                                commented). Keep the config next to it.
    standalone(cfg)             every parameter written out as MATLAB
                                literals; calls EphysProject /
                                EphysDataset (and the pure option
                                builders of EphysPipelineConfig) directly,
                                never the EphysPipeline runner, so it
                                documents exactly what a run does and
                                needs no config file. Each step does what
                                the runner's does (the behavior step's
                                trial pairing and approval included; an
                                output is kept, or written again with
                                Overwrite or OverwriteStale, by
                                EphysPipeline.outputDecision and its hash
                                recorded); the runner's cache of artifact
                                detections and its plan checks are left out. The
                                Analysis step runs EphysAnalysisRunner on
                                the analysis config, written out as its
                                JSON as it was when the script was made.
  Both return the script text; pass File= to write it (write()).
  standalone(cfg, Note=) adds comment lines to its header (a pipeline
  run's saved script names the run there; EphysPipeline.writeScript).
  With ICA.Enabled the standalone script carries the ICA section
  (artifactConfig.ICA, stepOptions.ICA), stops before any step on a
  dataset a run must not read (EphysPipeline.requireICA: with
  Selection "manual", components never chosen) and settles each
  dataset's ICA model and components (EphysDataset.prepareICA) before
  the steps, as the runner does; with it off, nothing of ICA is
  written but the config listing.

  The literal(value) helper renders strings, string lists, numbers
  (including Inf / NaN / []), logicals and structs so that
  eval(literal(v)) reproduces v.

  See also EphysPipelineConfig, EphysPipeline.
```

</details>

##### EphysPipelineScript.compact

```matlab
txt = compact(cfg, opts)
```

Script that loads the config JSON and drives EphysPipeline.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ConfigFile` | `(1,1) string` | `""` |  |
| `File` | `(1,1) string` | `""` |  |

##### EphysPipelineScript.literal

```matlab
s = literal(v)
```

MATLAB source text that evaluates back to V.

##### EphysPipelineScript.standalone

```matlab
txt = standalone(cfg, opts)
```

Script with every parameter written out; no config file needed.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `cfg` | `(1,1) EphysPipelineConfig` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `File` | `(1,1) string` | `""` |  |
| `Note` | `(1,:) string` | `string.empty(1,0)` | comment lines after the "Generated" line |

##### EphysPipelineScript.structLiteral

```matlab
L = structLiteral(name, s)
```

Lines "name = struct(); name.field = ...;" for a struct.

##### EphysPipelineScript.write

```matlab
write(file, txt)
```

Write script text to FILE (creating the folder).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |
| `txt` | `(1,1) string` | *(required)* |  |
