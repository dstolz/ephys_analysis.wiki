`EphysProject` is a `handle` class that discovers every recording under one root folder, wraps each as an [`EphysDataset`](API-EphysDataset), and runs batch operations over them. It holds shared configuration — probe, Python/conda, output root, scale, dtype, name pattern, reader options — and pushes it down into each dataset. The GUI builds one on every **Scan**; [`EphysPipeline`](API-EphysPipeline) builds one from a config's `Project.Root`. Both then call `refresh()`.

Source: [pipeline/@EphysProject/EphysProject.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysProject/EphysProject.m).

<!-- toc -->
**Contents**

- [Construction](#construction)
- [Properties](#properties)
  - [Order of Datasets](#order-of-datasets)
- [Discovery](#discovery)
- [Refreshing: headers plus manifests](#refreshing-headers-plus-manifests)
- [Dataset keys](#dataset-keys)
- [Unit identities](#unit-identities)
- [Batch operations](#batch-operations)
- [What the pipeline pushes, and what it leaves alone](#what-the-pipeline-pushes-and-what-it-leaves-alone)
- [Example](#example)
- [Error identifiers](#error-identifiers)
- [Reference](#reference)

<!-- /toc -->

## Construction

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");
P = EphysProject(root, ProbeFile=..., PythonExe=..., OutputRoot=...);
P = EphysProject(root, Recursive=false);      % only root and the folders directly in it
P = EphysProject(root, ReaderOptions=cfg.Acquisition);   % e.g. Open Ephys recording mode
P = EphysProject(root, AutoDiscover=false);   % set config, call P.discover() later
```

The constructor errors `EphysProject:NoRoot` when `root` does not exist. `EphysProject()` with no arguments returns an empty object, which is what dataset arrays and preallocation need. All constructor options are shared defaults; see the [Reference](#reference) for their types and values.

`OutputRoot` is the only one that is not copied verbatim: when it is set, each dataset's `OutputDir` becomes `OutputRoot/<Name>`; without it, `OutputDir` is `""` (outputs next to the recording). `Scale` defaults to `NaN`, which leaves each dataset its own recording's resolution for the `.bin` (`EphysDataset.binScale`).

## Properties

`Root` is the folder that was scanned and `Datasets` is a `1 x N` handle array of `EphysDataset`. Because they are handles, `P.Datasets(i).ProbeFile = ...` edits the dataset in place; there is no copy to write back. `NumDatasets` is `numel(Datasets)`.

The shared defaults — `ProbeFile`, `PythonExe`, `CondaEnv`, `OutputRoot`, `Scale`, `Dtype`, `NamePattern`, `Recursive`, `ReaderOptions`, `Manifest` — are plain public properties. They are read only by `discover` and `pushConfig`, so assigning one later changes nothing already discovered.

### Order of Datasets

`Datasets` follows `EphysReader.findAllRecordingFolders`, which asks each reader class in turn and takes a stable union. With mixed formats under one root, every folder `IntanReader` claims comes before every folder `BinaryReader` claims, those before every `OpenEphysReader` folder, and those before every `TDTReader` block (then any registered readers), regardless of where they sit in the tree. Index-based references are therefore fragile across scans of a changing tree; save dataset **keys** instead, which is what the pipeline config does.

## Discovery

`discover()` asks the [reader registry](API-Readers#the-registry) (Intan, universal binary, Open Ephys and TDT, plus registered readers) for every recording folder under `Root` (`EphysReader.findAllRecordingFolders(Root, true, Options=ReaderOptions)`), so a folder is a recording for the project exactly when it is one for [`DatasetTracker`](API-DatasetTracker) and the GUI. With `Recursive=false` only `Root` and the folders directly in it are asked (each non-recursively); deeper folders are not searched. `ReaderOptions` (the config's `Acquisition` section) decide what a recording folder is where a format allows several: an Open Ephys session is one dataset or one per recording depending on `OpenEphys.Recordings`. One `EphysDataset` is built per folder with `AutoMetadata=false` and the project's `ReaderOptions` — headers are not parsed yet, which keeps a scan of a large tree cheap — and `pushConfig` is applied to each. Hidden folders (a name starting with `.`, such as phy's `.phy`) are not searched. The count is printed. When nothing is found, `Datasets` is emptied and `EphysProject:NoData` warns.

A root that holds no recording but the pipeline's outputs (a copy or backup of an output root) is a project too: each folder laid out as the pipeline writes `<OutputRoot>/<Name>` becomes a dataset without a reader (`hasRecording()` false), with the warning `EphysProject:OutputsOnly` (`EphysProject.findOutputFolders(root, recursive)`). Its metadata comes from the saved derived signals, its outputs are read with `d.outputs()` ([`DatasetOutputs`](API-DatasetOutputs)), and refreshing writes nothing into its folder:

```matlab
P = EphysProject("S:\backup\EXTRACT");   % warns EphysProject:OutputsOnly
P.refresh();                             % metadata from the outputs; writes nothing
out = P.Datasets(1).outputs();           % u = out.Units; S = out.Extract
```

`pushConfig(d)` copies `ProbeFile`, `PythonExe`, `CondaEnv`, `Scale`, `Dtype`, `NamePattern`, `ReaderOptions`, `Manifest` (when set), `DatasetKey` and `OutputDir` (`OutputRoot/<Name>`, or `""` without an `OutputRoot` or for a dataset without its recording). It **overwrites** the dataset's `ProbeFile`, which is why neither the GUI nor the pipeline calls it after a scan: per-dataset probe assignments restored from manifests would be lost.

## Refreshing: headers plus manifests

`report = refresh(Name=Value)` is the operation behind the GUI's **Scan** and the one scripts and `EphysPipeline` call (`EphysPipeline` refreshes only the selected datasets), so a headless run and the app agree on the state of every dataset. Per dataset it does three things:

1. `refreshMetadata()` — header-only metadata (Fs, channels, duration, `PerFile`);
2. `applyManifest()` — restore the probe file, channel exclusions, tags and variables, manual artifact periods and moved artifact bounds, the common reference's left-out channels, an explicit sorting folder, the behavior file and the approved trial pairing from `<Folder>/<Name>_manifest.json`, as recorded, also while their files are not there; then, when no behavior file is recorded, `associateFolderBehavior()` — the dataset takes the one Epsych2 session file in its own folder (where the [Copy tab](Copy-Tab) puts it);
3. `writeManifest()` — rewrite the manifest with the fresh metadata; a dataset that had no manifest first takes `NewTags`.

With the [lab database](Lab-Database) on, a refresh also records what phy saved in a recorded sort since it was recorded. A dataset without its recording (a folder of outputs) is neither searched for an Epsych2 file nor given a manifest.

Headers are re-read only when `Force=true`, or when the dataset has no metadata yet (`Fs` is `NaN` or `PerFile` is empty). Step 1 is therefore nearly free on a second scan, while steps 2 and 3 always run unless switched off. A manifest that is there but cannot be read (not JSON, or an unknown schema) is neither applied nor rewritten: it is left as it is, and the report says so.

Step 3 writes `<Folder>/<Name>_manifest.json`, the one pipeline file that always goes into the raw recording folder, whatever the output root (the Open Ephys `"separate"` mode's part folders, which `discover` creates, aside). Pass `WriteManifest=false` to scan a read-only or archived tree.

| Option | Default | Effect |
| --- | --- | --- |
| `Datasets` | all | the indices of the datasets to refresh |
| `ApplyManifest` | `true` | restore per-dataset state from the manifest |
| `WriteManifest` | `true` | rewrite the manifest afterwards |
| `Force` | `false` | re-parse headers even when metadata is cached |
| `ProgressFcn` | none | called as `ProgressFcn(i, n, name)` before each dataset |
| `CancelFcn` | none | returns true to stop; the remaining datasets are left untouched |
| `NewTags` | none | [tags](API-TagSet) given to each dataset whose first manifest this refresh writes; an entry that is no valid tag, and those past 12, are left out with the warning `EphysProject:refresh:NewTags`. The app's Scan, `EphysPipeline` and the standalone script pass `Project.NewDatasetTags` when `Project.AutoTag` is on |

The report table has one row per dataset:

| Column | Meaning |
| --- | --- |
| `Dataset` | `d.Name` |
| `Key` | the dataset key (below) |
| `Metadata` | logical: step 1 succeeded |
| `Manifest` | logical: steps 2-3 succeeded |
| `New` | logical: the dataset had no manifest and has one now (it took `NewTags`) |
| `Message` | `""`, `"canceled"`, or `metadata: <msg>`, `manifest: <msg>` and `manifest not read (<why>), left as it is` joined by `"; "` |

Failures never interrupt the loop: they warn (`EphysProject:refresh:Metadata`, `EphysProject:refresh:Manifest`) and land in `Message`. `CancelFcn` is checked before the dataset is touched, so every row from the current one onward gets `Message = "canceled"` and both flags false; rows after the current one also have an empty `Dataset` and `Key`, because the loop stopped before filling them.

## Dataset keys

Folder leaves are not unique across a tree (`mouse1/sess1` and `mouse2/sess1`), so anything that has to name a dataset durably — the pipeline config's selection, the refresh report, the GUI table, a unit's `datasetKey` — uses the root-relative key instead: forward slashes, no leading separator, `"."` for the root itself, and the absolute path when the folder is not under `Root`.

| Method | Returns |
| --- | --- |
| `datasetKey(i)` | the key of dataset `i` |
| `datasetKeys()` | every key, in `Datasets` order |
| `findByKey(keys)` | the index of each key, `0` where not found |
| `EphysProject.relativeKey(root, folder)` | static: build a key |
| `EphysProject.normalizeKey(s)` | static: forward slashes, no trailing slash |
| `d = dataset(idxOrName)` | one dataset by index or by `Name` (the **first** match; `EphysProject:NoSuchDataset` when the name is unknown) |
| `dt = tracker(idxOrName)` | `dataset(idxOrName).tracker()` — the [`DatasetTracker`](API-DatasetTracker) inventory of that dataset's output folder |

`dataset("name")` matches on `Name`, the folder leaf, and silently returns the first match, so it is only safe when leaves are unique. `findByKey` is the version that cannot pick the wrong recording, and it reports `0` rather than erroring when a key is gone — which is what lets a saved selection survive a tree whose contents changed:

```matlab
idx = P.findByKey(["SUBJ-ID-1255_260908_103949" "SUBJ-ID-1255_260909_101500"]);
missing = idx == 0;
```

## Unit identities

`T = unitIdentities(Among=, NamePattern=)` reports how each dataset's sorted units will be labeled, before any sorting output is read. One row per dataset in scope: `Key`, `Name`, `Subject`, `RecordingStart`, `LabelSuffix` (`<subject>_<yyMMdd>T<HHmm>`, the tail of every unit label), `Status` and `Message`.

| `Status` | Meaning |
| --- | --- |
| `ok` | the name parses and the label suffix is unique in scope |
| `pattern` | the `NamePattern` itself cannot produce a label |
| `nomatch` | the dataset name does not match the pattern |
| `subject` | no subject token could be read |
| `datetime` | no recording start could be read |
| `collision` | another dataset in scope has the same subject and a recording start in the same minute, so the two would share unit labels; `Message` names them |

`Among` limits the scope (default: all datasets); `NamePattern` overrides each dataset's own, which is how the GUI previews an edited pattern. Names like `SUBJ-ID-1255_260908_103949` match the default pattern `{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` and give subject `SUBJ-ID-1255`; the prefix pattern `SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` gives `1255`.

## Batch operations

`T = gatherMetadata(Force=false)` calls `refreshMetadata` on every dataset whose `Fs` is still `NaN` (or on all of them with `Force=true`) and returns one row per dataset: `Name`, `Folder`, `NumFiles`, `NumChannels`, `Fs`, `Duration`, `AcqDate`, `Tags` (the tags joined with `;`, `""` for none; `TagSet.fromText(s, ";")` gives the set back), a `var_<name>` column per [dataset variable](API-DatasetVariables) (`var_probeDepth`: numbers when every value is a number, else strings; labels and units in the table's `VariableDescriptions` and `VariableUnits`; none when no dataset has a variable), `ChannelNames`, `HasProbe` (`ProbeFile` set and the file exists), `BinExists` (`d.BinFile` exists) and `HasKilosort` (the dataset's tracker has a run with `spike_clusters.npy`). With no datasets it returns a bare `table()` and warns `EphysProject:NoDatasets`.

Note the difference from `refresh`: `gatherMetadata` looks only at `Fs`, so a dataset with an `Fs` but an empty `PerFile` is not re-read here.

`infos = toBinAll(Name=Value...)` loops over `Datasets`, forwarding every argument to `EphysDataset.toBin`. It prints `[k/n] <name>` per dataset, catches per-dataset errors as warnings (`EphysProject:toBinFailed`) and continues. Each element has `Name`, `info` (`[]` on failure) and `error` (`""` on success).

For everything else — Kilosort4 sorting, derived signals, spike detection, exports — use [`EphysPipeline`](API-EphysPipeline), which loops over the project's selected datasets with a config, or loop over `P.Datasets` yourself.

## What the pipeline pushes, and what it leaves alone

`EphysPipeline.applyConfigToDatasets(cfg, P)` is the other writer of project and dataset state. It sets the project's `PythonExe`, `CondaEnv`, `OutputRoot`, `NamePattern` and `ReaderOptions` (the `Acquisition` section), then for every dataset sets `PythonExe`, `CondaEnv`, `ArtifactConfig` (the `Artifacts` and `Reference` sections), `ArtifactHandling`, `TrialConfig`, `ReaderOptions`, `NamePattern`, `DatasetKey` and `OutputDir` (`<OutputRoot>/<Name>`, or `""` when `Project.OutputRoot` is empty).

It never touches the state that lives in the manifest and belongs to the dataset: `ProbeFile`, `ExcludeChannels`, `ManualArtifacts`, `SortingDir`, `BehaviorFile`. It also leaves `Scale`, `Dtype` and `Manifest` alone. Changing a shared property on the project afterwards does not propagate by itself — call `pushConfig(d)` (accepting that it overwrites the probe) or re-`discover()`. A changed `ReaderOptions` or `Recursive` can change which folders are recordings, so re-`discover()` after changing either. `EphysPipeline(cfg)` without `Project=` builds the project with the config's `Project.Recursive` and `Acquisition` section.

## Example

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255", OutputRoot="D:\sorted");
rep = P.refresh();                                 % headers + manifests
any(~rep.Metadata | ~rep.Manifest)                 % anything failed?
T = P.gatherMetadata();

i = P.findByKey("SUBJ-ID-1255_260908_103949");
P.Datasets(i).ProbeFile = "C:\src\ephys_analysis\pipeline\probes\H64LP_4x16lin_probemap.json";
P.Datasets(i).writeManifest();

P.unitIdentities()                                  % check labels before sorting

cfg  = EphysPipelineConfig.load("D:\EPHYS\pipeline.json");
pipe = EphysPipeline(cfg, Project=P, Refresh=false);
pipe.run(Steps=["signals" "spikes"]);
```

## Error identifiers

| Identifier | Raised when |
| --- | --- |
| `EphysProject:NoRoot` | the constructor's root folder does not exist |
| `EphysProject:NoSuchDataset` | `dataset("name")` found no dataset with that `Name` |
| `EphysProject:NoData` | *warning*: `discover` found no recordings under `Root` |
| `EphysProject:NoDatasets` | *warning*: `gatherMetadata` on an empty project |
| `EphysProject:refresh:Metadata` | *warning*: `refreshMetadata` threw for one dataset |
| `EphysProject:refresh:Manifest` | *warning*: `applyManifest` or `writeManifest` threw for one dataset |
| `EphysProject:refresh:NewTags` | *warning*: a `NewTags` entry is no valid tag, or past the 12 a dataset can hold |
| `EphysProject:refresh:Curation` | *warning*: what phy saved in a sort could not be recorded for the lab database |
| `EphysProject:OutputsOnly` | *warning*: `discover` found no recording, only folders of pipeline outputs, which are the datasets |
| `EphysProject:toBinFailed` | *warning*: `toBin` threw for one dataset |

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@EphysProject/EphysProject.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysProject/EphysProject.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Root` | `(1,1) string` = `""` |  |  |
| `Datasets` | `(1,:) EphysDataset` = `EphysDataset.empty(1,0)` |  |  |
| `ProbeFile` | `(1,1) string` = `""` |  | Shared defaults pushed into each dataset |
| `PythonExe` | `(1,1) string` = `""` |  |  |
| `CondaEnv` | `(1,1) string` = `""` |  |  |
| `OutputRoot` | `(1,1) string` = `""` |  | per-dataset output goes under OutputRoot/&lt;Name&gt; |
| `Scale` | `(1,1) double` = `NaN` |  | .bin units per uV; NaN = each dataset's own (EphysDataset.binScale) |
| `Dtype` | `(1,1) string` = `"int16"` |  |  |
| `Manifest` |  |  | optional shared Manifest |
| `NamePattern` | `(1,1) string` = `EphysDataset.DefaultNamePattern` |  | parseNameTokens pattern splitting dataset names into the SubjectID, Date and Time that label sorted units (see unitIdentities). |
| `Recursive` | `(1,1) logical` = `true` |  | discover() searches every sub-folder of Root; false = only Root and the folders directly in it. |
| `ReaderOptions` | `struct` = `struct()` |  | Reader options (the pipeline config's Acquisition section), used to find the recordings (Open Ephys recording modes) and pushed into every dataset. |
| `NumDatasets` |  | Dependent |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = EphysProject(root, opts)`](#ephysprojectephysproject) | Discover and batch many recordings to Kilosort4. |

#### Public methods

| Method | Description |
| --- | --- |
| [`d = dataset(obj, idxOrName)`](#ephysprojectdataset) | Return one dataset by index or by Name. |
| [`key = datasetKey(obj, idx)`](#ephysprojectdatasetkey) | Stable key for dataset IDX: its folder relative to Root. |
| [`keys = datasetKeys(obj)`](#ephysprojectdatasetkeys) | Relative-path keys of every dataset (1 x N string). |
| [`discover(obj)`](#ephysprojectdiscover) | Find every recording folder under Root (any reader). |
| [`idx = findByKey(obj, keys)`](#ephysprojectfindbykey) | Dataset indices for relative keys (0 where not found). |
| [`T = gatherMetadata(obj, opts)`](#ephysprojectgathermetadata) | Parse headers for every dataset and return a summary table. |
| [`pushConfig(obj, d)`](#ephysprojectpushconfig) | Copy shared defaults into one EphysDataset. |
| [`report = refresh(obj, opts)`](#ephysprojectrefresh) | Parse headers and restore/refresh each dataset's manifest. |
| [`infos = toBinAll(obj, varargin)`](#ephysprojecttobinall) | Stream a Kilosort4 .bin for every dataset in the project. |
| [`dt = tracker(obj, idxOrName)`](#ephysprojecttracker) | DatasetTracker inventory for one dataset (by index or Name). |
| [`T = unitIdentities(obj, opts)`](#ephysprojectunitidentities) | How each dataset's sorted units are labeled. |

#### Static methods

| Method | Description |
| --- | --- |
| [`[folders, names] = findOutputFolders(root, recursive)`](#ephysprojectfindoutputfolders) | Folders under ROOT that hold a dataset's pipeline outputs. |
| [`s = normalizeKey(s)`](#ephysprojectnormalizekey) | Forward slashes, no trailing slash. |
| [`name = outputFolderName(folder, files)`](#ephysprojectoutputfoldername) | The dataset name of a folder of pipeline outputs. |
| [`key = relativeKey(root, folder)`](#ephysprojectrelativekey) | FOLDER relative to ROOT as a forward-slash key. |

#### Method details

##### EphysProject.EphysProject

```matlab
obj = EphysProject(root, opts)
```

Discover and batch many recordings to Kilosort4.

Source: [pipeline/@EphysProject/EphysProject.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysProject/EphysProject.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `ProbeFile` | `(1,1) string` | `""` |  |
| `PythonExe` | `(1,1) string` | `""` |  |
| `CondaEnv` | `(1,1) string` | `""` |  |
| `OutputRoot` | `(1,1) string` | `""` |  |
| `Scale` | `(1,1) double` | `NaN` |  |
| `Dtype` | `(1,1) string` | `"int16"` |  |
| `NamePattern` | `(1,1) string` | `EphysDataset.DefaultNamePattern` |  |
| `Recursive` | `(1,1) logical` | `true` |  |
| `ReaderOptions` | `struct` | `struct()` |  |
| `Manifest` |  | `[]` |  |
| `AutoDiscover` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  A project scans a root directory for recording folders (any reader),
  wraps each as an EphysDataset, and provides batch operations: gather
  metadata into a table, write all .bin files, and launch Kilosort4 for
  every dataset. Shared configuration (probe, python/conda, output root,
  scale, dtype) is pushed down into each EphysDataset.

  Construction
  ------------
    P = EphysProject(root)
    P = EphysProject(root, ProbeFile=..., PythonExe=..., OutputRoot=...)

  Workflow
  --------
    P = EphysProject("D:\experiments");
    P.refresh();                   % headers + per-dataset manifests
    T = P.gatherMetadata();        % one row per dataset
    P.toBinAll();                  % stream every dataset's .bin
  Sorting goes through EphysPipeline (runSorting).

  Outputs without the recordings
  ------------------------------
  A root that holds no recording but the pipeline's outputs (a copy of
  an OutputRoot, e.g. a backup) gives one dataset per output folder,
  with a warning (EphysProject:OutputsOnly; see findOutputFolders):
    P = EphysProject("S:\backup\EXTRACT");
    P.refresh();                   % metadata from the outputs; nothing written
    u = P.Datasets(1).outputs().Units;
  Their hasRecording() is false: nothing that reads a recording runs.
  A version folder <name>_v<n> that the pipeline's output transfer
  made beside an earlier copy is the dataset <name> again (its key
  keeps the folder's name): see outputFolderName.

  See also EPHYSDATASET.
```

</details>

##### EphysProject.dataset

```matlab
d = dataset(obj, idxOrName)
```

Return one dataset by index or by Name.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idxOrName` |  | *(required)* |  |

##### EphysProject.datasetKey

```matlab
key = datasetKey(obj, idx)
```

Stable key for dataset IDX: its folder relative to Root.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idx` | `(1,1) double` | *(required)* | `mustBeInteger, mustBePositive` |

<details><summary>Help text</summary>

```text
  Names (folder leaves) are not unique across a project tree, so
  selections saved to a pipeline config use these keys. Forward
  slashes, no leading separator; the Root itself is ".".
```

</details>

##### EphysProject.datasetKeys

```matlab
keys = datasetKeys(obj)
```

Relative-path keys of every dataset (1 x N string).

##### EphysProject.discover

```matlab
discover(obj)
```

Find every recording folder under Root (any reader).

<details><summary>Help text</summary>

```text
  One EphysDataset is created per folder with AutoMetadata=false
  (its reader inventories the folder, which for Intan *.rhd
  files reads each header not yet in the RecordingFileIndex);
  shared config is pushed into each. Folder discovery is
  delegated to the EphysReader registry (as in DatasetTracker) so
  the project and the tracker agree on what counts as a recording.
  With Recursive false only Root and the folders directly in it
  are recordings; deeper folders are not searched. ReaderOptions
  decide what a recording folder is where a format allows
  several (Open Ephys recording modes). When Root holds no
  recording, its folders of pipeline outputs are the datasets
  instead (findOutputFolders), with a warning
  (EphysProject:OutputsOnly): their outputs can be read, but
  nothing that reads a recording runs on them.
```

</details>

##### EphysProject.findByKey

```matlab
idx = findByKey(obj, keys)
```

Dataset indices for relative keys (0 where not found).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `keys` | `(1,:) string` | *(required)* |  |

##### EphysProject.findOutputFolders

```matlab
[folders, names] = findOutputFolders(root, recursive)
```

Folders under ROOT that hold a dataset's pipeline outputs.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `root` | `(1,1) string` | *(required)* |  |
| `recursive` | `(1,1) logical` | `true` |  |

<details><summary>Help text</summary>

```text
  FOLDERS = EphysProject.findOutputFolders(ROOT, RECURSIVE) are
  the folders (1 x N string, in listing order) laid out as the
  pipeline writes <OutputRoot>/<Name>: holding a .mat, .npz or
  .nwb named after the folder (its name, then "_", "-", "." or
  a space, as DatasetOutputs finds them), its
  <name>_manifest.json or <name>_artifacts.json, or a sort run
  folder (kilosort4 or si_<sorter>) with a params.py. A version
  folder <name>_v<n> (OutputTransfer's IfExists "version")
  whose outputs are named after <name> counts too. RECURSIVE
  false looks only at ROOT and the folders directly in it. Only
  names are compared, no file is opened. discover uses this
  when ROOT holds no recording.
  [FOLDERS, NAMES] = ... also returns each folder's dataset name
  (outputFolderName): its own, or <name> for a version folder.
```

</details>

##### EphysProject.gatherMetadata

```matlab
T = gatherMetadata(obj, opts)
```

Parse headers for every dataset and return a summary table.

Source: [pipeline/@EphysProject/gatherMetadata.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysProject/gatherMetadata.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Force` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  T = P.gatherMetadata() calls refreshMetadata on each dataset (header-only;
  no amplifier data is read) and returns a table with one row per dataset:
    Name, Folder, NumFiles, NumChannels, Fs, Duration, AcqDate, Tags,
    <variable columns>, ChannelNames, HasProbe, BinExists, HasKilosort

  Tags is the dataset's tags (EphysDataset.Tags) as one string joined with
  ";" (TagSet.ExportDelimiter), "" when it has none; TagSet.fromText(s, ";")
  gives the set back.

  The dataset's variables (EphysDataset.Variables) follow Tags as one column
  per variable named var_<name> (var_probeDepth), a number column when every
  dataset's value is a number and a string column otherwise, with the
  variable's label and units in the table's VariableDescriptions and
  VariableUnits (DatasetVariables.columns). No column when no dataset has a
  variable.

  HasProbe/BinExists test the dataset's assigned probe and canonical .bin
  path; HasKilosort comes from the dataset's DatasetTracker (true when any
  kilosort4 run under its output folder produced spike results).

  T = P.gatherMetadata(Force=true) re-parses even datasets that already have
  metadata.

  See also EphysDataset.refreshMetadata, EphysDataset.tracker,
  EphysProject.discover.
```

</details>

##### EphysProject.normalizeKey

```matlab
s = normalizeKey(s)
```

Forward slashes, no trailing slash.

##### EphysProject.outputFolderName

```matlab
name = outputFolderName(folder, files)
```

The dataset name of a folder of pipeline outputs.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | *(required)* |  |
| `files` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  NAME = EphysProject.outputFolderName(FOLDER) is FOLDER's own
  name, except for a version folder <name>_v<n> (as
  OutputTransfer's IfExists "version" makes them, the
  dataset's outputs copied again beside an earlier copy):
  when no output in it is named after the folder and one is
  named after <name>, the dataset is <name>, so its files are
  found (DatasetOutputs) and its units labeled from <name>.
  NAME = EphysProject.outputFolderName(FOLDER, FILES) takes the
  names of the files directly in FOLDER instead of listing it.
```

</details>

##### EphysProject.pushConfig

```matlab
pushConfig(obj, d)
```

Copy shared defaults into one EphysDataset.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `d` | `(1,1) EphysDataset` | *(required)* |  |

<details><summary>Help text</summary>

```text
  Also sets its NamePattern and DatasetKey (folder relative to Root),
  which label its sorted units, and its OutputDir:
  <OutputRoot>/<Name>, or "" (outputs next to the recording)
  without an OutputRoot. A dataset without its recording
  (hasRecording false) keeps "": its outputs are in its folder.
```

</details>

##### EphysProject.refresh

```matlab
report = refresh(obj, opts)
```

Parse headers and restore/refresh each dataset's manifest.

Source: [pipeline/@EphysProject/refresh.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysProject/refresh.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Datasets` | `(1,:) double` | `1:obj.NumDatasets` |  |
| `ApplyManifest` | `(1,1) logical` | `true` |  |
| `WriteManifest` | `(1,1) logical` | `true` |  |
| `Force` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |
| `CancelFcn` |  | `[]` |  |
| `NewTags` |  | `{}` |  |

<details><summary>Help text</summary>

```text
  P.refresh() runs, for every dataset in the project (or Datasets=):
    1. refreshMetadata()  - header-only metadata (Fs, channels, duration).
                            A reader may keep what it read from each
                            file on this machine (RecordingFileIndex:
                            IntanReader's *.rhd headers), so only the
                            files new or changed since the last scan
                            are opened; refresh saves that index
    2. applyManifest()    - restore probe, exclusions, tags, manual artifacts,
                            sorting and behavior associations from disk
                            (as recorded, also while their files are not
                            there); then associateFolderBehavior() - a
                            dataset with no behavior file takes the one
                            Epsych2 session file in its own folder (where
                            the Copy tab puts it)
    3. writeManifest()    - rewrite the manifest with the fresh metadata;
                            a dataset that had no manifest (a scan finds
                            it for the first time) first takes NewTags
    4. with the lab database on, what phy saved in the recorded sort
       since it was recorded is captured (LabCapture.curation)
  A dataset without its recording (EphysDataset.hasRecording false: a
  folder of pipeline outputs) takes its metadata from those outputs, and
  nothing is written to its folder, which is often a backup.
  A manifest that is there but cannot be read (not JSON, or an unknown
  schema) is neither applied nor rewritten: applyManifest warns, and the
  report says so. This is what the GUI's Scan does and what scripts /
  EphysPipeline call, so headless runs and the app agree on the state of
  each dataset.

  Options
    Datasets       indices into Datasets to refresh (default: all)
    ApplyManifest  logical (default true)
    WriteManifest  logical (default true)
    Force          logical (default false)  re-parse headers even if cached:
                   those a dataset already holds, and those the
                   RecordingFileIndex holds of an unchanged file
    ProgressFcn    ProgressFcn(i, n, name) called before each dataset
    CancelFcn      returns true to stop early (remaining datasets untouched)
    NewTags        tags given to each dataset whose first manifest this
                   refresh writes (default none; Project.NewDatasetTags
                   with Project.AutoTag). Lenient, like a manifest's
                   tags: entries that are no valid tag, and those past
                   TagSet.MaxTags, are left out with a warning
                   (EphysProject:refresh:NewTags). Added to the tags the
                   dataset holds, unless that would pass TagSet.MaxTags.

  Returns a table (Dataset, Key, Metadata, Manifest, New, Message), one
  row per dataset refreshed: Metadata / Manifest are logical success
  flags, New is true for a dataset that had no manifest and has one now
  (it took NewTags); failures warn and are recorded here instead of
  interrupting the loop.
  Tags a manifest holds that are not valid are dropped by applyManifest
  (warning EphysDataset:applyManifest:Tags); the warning's text goes into
  that row's Message, and the row's Manifest flag stays true.

  See also EphysDataset.refreshMetadata, EphysDataset.applyManifest,
  EphysDataset.associateFolderBehavior, EphysDataset.writeManifest.
```

</details>

##### EphysProject.relativeKey

```matlab
key = relativeKey(root, folder)
```

FOLDER relative to ROOT as a forward-slash key.

<details><summary>Help text</summary>

```text
  Returns "." when FOLDER is ROOT, and the absolute folder (with
  forward slashes) when FOLDER is not under ROOT.
```

</details>

##### EphysProject.toBinAll

```matlab
infos = toBinAll(obj, varargin)
```

Stream a Kilosort4 .bin for every dataset in the project.

Source: [pipeline/@EphysProject/toBinAll.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@EphysProject/toBinAll.m)

<details><summary>Help text</summary>

```text
  INFOS = P.toBinAll() loops over P.Datasets and calls toBin on each,
  returning a struct array of the per-dataset results. Any name-value
  arguments are forwarded verbatim to EphysDataset.toBin (e.g. Filter=true,
  ChannelOrder=..., Blank=true). Errors on one dataset are caught and logged
  so the batch continues; the failing entry's info is [] with an .error.

  INFOS(i) has fields: Name, info (the toBin result struct or []), error.

  See also EphysDataset.toBin.
```

</details>

##### EphysProject.tracker

```matlab
dt = tracker(obj, idxOrName)
```

DatasetTracker inventory for one dataset (by index or Name).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `idxOrName` |  | *(required)* |  |

<details><summary>Help text</summary>

```text
  Convenience wrapper over EphysDataset.tracker so GUIs/scripts can
  ask the project for a dataset's *.bin / probe / kilosort4
  inventory in one call. See also EphysDataset.tracker, DATASETTRACKER.
```

</details>

##### EphysProject.unitIdentities

```matlab
T = unitIdentities(obj, opts)
```

How each dataset's sorted units are labeled.

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Among` | `(1,:) double` | `1:obj.NumDatasets` |  |
| `NamePattern` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  T = P.unitIdentities() has one row per dataset: Key, Name, Subject,
  RecordingStart, LabelSuffix ("<subject>_<yyMMdd>T<HHmm>", the tail of
  its unit labels), Status and Message. Status is "ok"; why the name
  cannot label units ("pattern" | "nomatch" | "subject" | "datetime",
  see EphysDataset.nameIdentity); or "collision" when another dataset
  in scope has the same LabelSuffix (same subject, recording start in
  the same minute), so the two would share unit labels.

  Options: Among (dataset indices in scope, default all) and
  NamePattern (use this pattern instead of each dataset's own, e.g.
  an edit not yet applied).
```

</details>
