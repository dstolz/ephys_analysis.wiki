`EphysPipelineScript` writes MATLAB scripts that reproduce a config's run. It is a static class: nothing to construct. The GUI's **File → Generate script** calls it.

**Source:** [`pipeline/@EphysPipelineScript/EphysPipelineScript.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysPipelineScript/EphysPipelineScript.m)

```matlab
txt = EphysPipelineScript.compact(cfg, ConfigFile="D:\EPHYS\pipeline.json", File="run_1255.m");
txt = EphysPipelineScript.standalone(cfg, File="run_1255_standalone.m");
```

Both return the script text and write the file when `File=` is given.

## The two forms

| | `compact` | `standalone` |
| --- | --- | --- |
| Shape | loads the JSON config, builds an `EphysPipeline`, prints `plan()`, then one `pipe.<step>()` call per step | every parameter written out as MATLAB literals, in `%%` sections |
| Disabled steps | written commented out | left out |
| Needs the config file | yes, keep it next to the script | no; the config JSON is embedded in the header comment |
| Mentions the runner | yes | never (`EphysPipeline(`, `EphysPipelineConfig.load(` and `pipe.` are all absent, and a test enforces it) |
| Calls | pipeline step methods | `EphysProject` (with `Recursive` and the `Acquisition` section as a `readerOptions` literal passed as `ReaderOptions`) + `refresh`, then `EphysDataset` methods directly: `artifactIntervals`, `runSpikeInterface` or `runKilosort` (by `Sorting.Engine`), `toMat`, `spikesToMat`, `exportChronux`, `exportFieldTrip`, `exportEpochs` (per `Export.Formats`), and the Epsych2 functions |
| Override hints | output root, selection and execution mode, as comments | the literals themselves |

Both produce the same output files for the same config: `_extract*.mat`, `_spikes.mat`, `_chronux.mat`, `_fieldtrip.mat` and `si_config.json` match, which the test suite checks (the `_epochs.mat` file and the native Kilosort4 engine are not part of that comparison).

Two things to know about the standalone form:

- it still calls `EphysPipelineConfig`'s **option builders** (`signalOptions`, `spikeChannels`, `exportOptions`) to turn settings into method options, so it is not free of the config class, only of the runner;
- its behavior section loads and saves the Epsych2 session but **does not pair trials** (so `Behavior.AutoApprove` has no effect either). With `Behavior.PairTrials` on, a pipeline run writes the pairing columns into `<Name>_behavior.mat` and the standalone script does not. An `epochs` export with `EpochSource = "behavior"` needs those columns (`TrialOnset`), so it fails on a behavior file the standalone script wrote. Add `ds.pairTrials` / `behaviorToMat(Pairing=…)` yourself if you need them ([Behavior and trial pairing](Behavior-and-Trial-Pairing)).

## Helpers

| Static | Does |
| --- | --- |
| `literal(v)` | renders strings, string lists, numbers (`Inf`, `NaN`, `[]`), logicals, cell arrays and structs so that `eval(literal(v))` reproduces `v` |
| `structLiteral(name, s)` | the same for a whole struct, as assignment lines |
| `write(file, txt)` | writes a script file (not atomic) |

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysPipelineScript:NoConfigFile` | `compact` was called without `ConfigFile=` on a config that has never been saved |
| `EphysPipelineScript:CannotWrite` | the file could not be written |
| `EphysPipelineScript:Literal` | a value cannot be rendered as a literal |

Tested by [`test_EphysPipelineScript.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_EphysPipelineScript.m), which also checks both scripts are `checkcode`-clean and produce identical outputs.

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
| `s = inlineStruct(v)` | private, Static |  |
| `e = outDirExpr(setting)` | private, Static | Expression for a step's output folder for dataset d. |
| `L = stepFooter(enabled)` | private, Static |  |
| `L = stepHeader(title, enabled)` | private, Static |  |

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
    compact(cfg, ConfigFile=)   a short script that loads the JSON config
                                and calls one EphysPipeline method per
                                step (disabled steps are written out
                                commented). Keep the config next to it.
    standalone(cfg)             every parameter written out as MATLAB
                                literals; calls EphysProject /
                                EphysDataset (and the pure option
                                builders of EphysPipelineConfig) directly,
                                never the EphysPipeline runner, so it
                                documents exactly what a run does and
                                needs no config file.
  Both return the script text; pass File= to write it (write()).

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
