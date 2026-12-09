`DatasetRuns` is the run engine and cache behind the [dataset browser](API-DatasetBrowser): it runs one function over many datasets, reports progress and stops on a cancel, and keeps each dataset's value under a name. A kept value is reused while the identity of what was computed stays the same and, when a `StampFcn` is given, while the stamp of the dataset's outputs ([`outputsStamp`](API-Analysis-Functions#outputsstamp)) does too, so asking again does no I/O. `MaxIds` keeps the values of earlier settings beside the last ones (the browser keeps 5), so going back to them computes nothing, and `Workers=` computes the datasets on process workers. `epochMatrix` keeps its parts in one, and `DatasetBrowser.forEach` runs any per-dataset code through it; a script can use one directly, given an `EphysAnalysisRunner` that has found its datasets. The browser's side is described under [`forEach`](Dataset-Browser-Scripting#foreach) and [The cache and the result file](Dataset-Browser-Scripting#the-cache-and-the-result-file).

```matlab
runs = DatasetRuns();
fn = @(src) height(src.trials);                                  % src: a dataset's analysis source
stamp = @(key) outputsStamp(runner.Outputs(runner.index(key)));  % changes when the dataset's outputs do
[values, T] = runs.run(runner, keys, fn, Name="nTrials", StampFcn=stamp);   % computed: T.status "done"
[values, T] = runs.run(runner, keys, fn, Name="nTrials", StampFcn=stamp);   % again: "cached", no I/O
```

Here `runner` is an `EphysAnalysisRunner` that has found its datasets, and `keys` are dataset keys.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [analysis/DatasetRuns.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetRuns.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [DatasetRuns.DatasetRuns](#datasetrunsdatasetruns)
  - [DatasetRuns.defaultId](#datasetrunsdefaultid)
  - [DatasetRuns.forget](#datasetrunsforget)
  - [DatasetRuns.fromStruct](#datasetrunsfromstruct)
  - [DatasetRuns.idText](#datasetrunsidtext)
  - [DatasetRuns.message](#datasetrunsmessage)
  - [DatasetRuns.run](#datasetrunsrun)
  - [DatasetRuns.status](#datasetrunsstatus)
  - [DatasetRuns.toStruct](#datasetrunstostruct)
  - [DatasetRuns.value](#datasetrunsvalue)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Entries` |  | SetAccess=private | struct array: name, key, idText, stamp, status ("done" \| "skipped"), message, seconds, value, created; of one name and key, the one used last is last |
| `Last` | `table` = `table()` | SetAccess=private | the last run's T |
| `MaxIds` | `(1,1) double {mustBeInteger, mustBePositive}` = `1` |  | the ids (settings) kept per name and dataset; the least recently used goes first |
| `Schema` | = `"dataset-runs"` | Constant, Hidden |  |
| `Version` | = `2` | Constant, Hidden | 2: entries hold the outputs' stamp |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = DatasetRuns()`](#datasetrunsdatasetruns) | Per-dataset results, computed once and kept: a run engine and its cache. |

#### Public methods

| Method | Description |
| --- | --- |
| [`forget(obj, name, keys)`](#datasetrunsforget) | Drop entries: every one, NAME's, or NAME's for KEYS (empty KEYS: none). |
| [`m = message(obj, name, key, id)`](#datasetrunsmessage) | The message kept with (NAME, KEY) and ID (without ID, the entry used last): why a dataset was skipped ("" for none, or when it was done). |
| [`[values, T] = run(obj, source, keys, fn, opts)`](#datasetrunsrun) | FN over the datasets KEYS of SOURCE, reusing the kept values (see the class help). |
| [`st = status(obj, name, keys, id, opts)`](#datasetrunsstatus) | Per key: "current", "skipped", "old" or "" (see the class help). |
| [`s = toStruct(obj)`](#datasetrunstostruct) | schema, version and entries: a struct save(..., '-v7.3') holds. |
| [`v = value(obj, name, key, id)`](#datasetrunsvalue) | The kept value of (NAME, KEY) and ID; without ID, the entry used last whatever its id; [] when none. |

#### Static methods

| Method | Description |
| --- | --- |
| [`id = defaultId(fn)`](#datasetrunsdefaultid) | run's default Id: FN's text and, for an anonymous function, what it captured. |
| [`obj = fromStruct(s)`](#datasetrunsfromstruct) | The DatasetRuns that toStruct gave S. |
| [`txt = idText(id)`](#datasetrunsidtext) | The canonical text of an id: jsonencode, non-finite numbers as strings. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `cancelAt(obj, T, idx, ME)` | private | Mark the datasets IDX (rows of T; IDX(1) the one canceled at) canceled, keep T, raise DatasetRuns:Canceled. |
| `res = computeRemote(load, fn, nIn, row)` | Hidden, Static | computeOne on a process worker (run's Workers): FN's CHECK does nothing there; the source is released with the default. |
| `[T, values] = computeTodo(obj, T, values, todo, stamps, job, ctx)` | private | The datasets TODO (rows of T) on process workers (run's Workers), else here. |
| `dropBefore(obj, name, key, txt, stamp, useStamp)` | private | Before (NAME, KEY) is computed for id TXT: drop its entry of that id, those of another stamp, and with MaxIds 1 every one. |
| `E = emptyEntries()` | private, Static |  |
| `e = entryIndex(obj, name, key, txt)` | private | The entry of (NAME, KEY) and id text TXT; without TXT, the one used last whatever its id ([] = none). |
| `[T, values, canceled] = settle(obj, T, values, j, res, stamp, ctx)` | private | Take dataset J's computeOne result RES: its row of T, its value, its entry, its log line. |
| `store(obj, name, key, txt, stamp, status, message, seconds, value)` | private |  |
| `touch(obj, e)` | private | Entry E was used: it goes last (with MaxIds above 1 the first of its name and key goes first). |
| `trim(obj)` | private | At most MaxIds entries per name and key: the ones used least recently (first) go. |

#### Method details

##### DatasetRuns.DatasetRuns

```matlab
obj = DatasetRuns()
```

Per-dataset results, computed once and kept: a run engine and its cache.

Source: [analysis/DatasetRuns.m](https://github.com/dstolz/ephys_analysis/blob/main/analysis/DatasetRuns.m)

<details><summary>Help text</summary>

```text
  R = DatasetRuns() keeps one entry per (name, dataset key): the
  identity of what was computed (its idText), the stamp of the
  dataset's outputs it was computed from (outputsStamp), the status
  ("done" or "skipped"), a message, the seconds it took and the
  value. run() computes a function over datasets, reporting progress
  and stopping on a cancel, and reuses each dataset's entry while its
  identity and its stamp are the same:

    runs = DatasetRuns();
    [values, T] = runs.run(runner, keys, @(src) height(src.trials), Name="nTrials");
    [values, T] = runs.run(runner, keys, fn, Name="psth", Id=ID);   % again: "cached", no I/O

  epochMatrix keeps its parts here, and DatasetBrowser.forEach keeps
  any per-dataset code's results.

  MaxIds (default 1) is how many identities (settings) are kept per
  name and dataset: with 1, a new id replaces the entry; with more,
  the entries of earlier ids stay (switching back to them computes
  nothing) and the one used least recently goes once there are more.
  An entry of another stamp (the outputs changed) is dropped when the
  dataset is computed, whatever its id.

  [VALUES, T] = run(R, SOURCE, KEYS, FN, Name=Value)
    SOURCE   an EphysAnalysisRunner that has found its datasets (each
             dataset's source is SOURCE.source(key), its outputs
             SOURCE.Outputs(k)), or a function SRC = SOURCE(key)
    KEYS     the dataset keys (string), in the order of VALUES and T
    FN       VALUE = FN(SRC), FN(SRC, INFO) or FN(SRC, INFO, CHECK) by
             nargin(FN): INFO is the dataset's row of Info (a one-row
             table; key and name without Info), CHECK the CheckFcn
             (a function that does nothing without one)
    VALUES   {numel(KEYS) x 1}: each dataset's value ([] where skipped,
             failed or canceled)
    T        table, one row per key: key, name, status ("done" =
             computed now, "cached" = the kept value, "skipped",
             "error" or "canceled"), message, seconds (what the
             computation took; a cached or skipped entry's, when it
             was computed). R.Last holds it too, also after a cancel
  Options
    Name         the cache name ("" = keep nothing: compute every
                 dataset, store none)
    Id           the identity of what FN computes (any value
                 jsonencode takes; see idText). A kept entry is used
                 only while its id text equals this one. Default:
                 defaultId(FN), FN's text and, for an anonymous
                 function, the values it captured. Edits to the code
                 FN calls do not change it: pass Recompute=true then
    StampFcn     STAMP = StampFcn(key): text that changes when the
                 dataset's outputs change (e.g. outputsStamp of its
                 DatasetOutputs), called before each dataset. A kept
                 entry, done or skipped, is used only while its stamp
                 equals this one; otherwise the dataset is computed
                 again, as for another id. [] (default): stamps are
                 not compared, and the entries computed keep "" as
                 their stamp
    Info         table with a key column (and any others, e.g. name,
                 subject, date, tags): the row passed to FN; its name
                 column names the datasets in T
    Recompute    false (default); true: drop NAME's kept entries of
                 KEYS first, then compute every dataset, so a run that
                 fails or is canceled partway leaves no old entry of
                 the datasets it did not finish
    ProgressFcn  ProgressFcn(fraction, message) before each dataset
    CheckFcn     CheckFcn() called before each dataset, and passed to
                 FN as CHECK for its own cancel points
    LogFcn       LogFcn(message) after each dataset ([] = quiet, the
                 default)
    SkipIds      error identifiers that mean "nothing to compute"
                 (e.g. "selectUnits:NoUnits"): such a dataset is kept
                 as "skipped" with the message, and reported so
                 without I/O while the id and the stamp hold
    ReleaseFcn   ReleaseFcn(SRC) after each dataset computed here (not
                 one reused): the default clears SRC.outputs' cache
                 (DatasetOutputs.clearCache), so one dataset's signals
                 are held at a time; [] = none. A dataset computed on
                 a worker is always released with the default (its
                 source is the worker's own)
    LocalFcn     TF = LocalFcn(key), with Workers: true computes the
                 dataset here, not on a worker (e.g. its data are in
                 memory here: DatasetCache). Called once per dataset to
                 compute, in KEYS' order, before any goes to the
                 workers; [] (default) = none here
    Workers      0 (default): compute here, one dataset after the
                 other. N >= 1: when two or more datasets are to be
                 computed, compute up to N at once on process workers
                 (Parallel Computing Toolbox, parfeval): the open
                 process pool, else one of N workers started (parpool
                 "Processes"; it stays open until its idle timeout).
                 The stamps, the kept entries and the reports stay
                 here; a worker loads the dataset's source itself
                 (loadAnalysisSource of the runner's outputs, sent
                 without the data their cache holds here, which stay;
                 or SOURCE(key)), runs FN with
                 a CHECK that does nothing, and releases the source.
                 FN, SOURCE (a function) and what they capture are
                 copied to the workers: a handle they capture is a copy
                 there. ProgressFcn and LogFcn report each dataset as
                 it finishes; CheckFcn is called here while waiting,
                 and a cancel stops the workers' datasets. Without the
                 toolbox, or when no process pool can be had, the
                 datasets are computed here with the warning
                 DatasetRuns:Serial. On a worker Workers is ignored
  A dataset's kept entry (of this id, and with MaxIds 1 of any id) is
  dropped before the dataset is computed, so
  whatever happens next never leaves an old value behind. Any error
  but a skip leaves no entry: the dataset is "error", with the
  warning DatasetRuns:DatasetFailed, and is tried again next run (an
  error of StampFcn too, which leaves the entry as it was). An error
  whose identifier ends in ":Canceled" (from ProgressFcn, CheckFcn,
  StampFcn, SOURCE or FN) marks that dataset and the ones after it
  "canceled" (with Workers: every dataset not finished), keeps the
  ones finished, and raises DatasetRuns:Canceled (the original error
  as its cause).

  Other methods
    ST = status(R, NAME, KEYS, ID, Stamps=)   per key: "current" (a
                 "done" entry of that id), "skipped" (a "skipped"
                 one), "old" (only entries of other ids, or, with
                 Stamps (text, one per key), of another stamp) or ""
                 (none)
    V = value(R, NAME, KEY, ID)   the kept value of that id ([] when
                 none); without ID, the entry used last, whatever its id
    M = message(R, NAME, KEY, ID)   the kept message: why a skipped
                 dataset was skipped ("" when none, or when it was
                 done); ID as for value
    forget(R), forget(R, NAME), forget(R, NAME, KEYS)   drop entries
                 (every one, NAME's, NAME's of KEYS; empty KEYS drops
                 nothing)
    S = toStruct(R); R = DatasetRuns.fromStruct(S)   a struct that
                 save(..., '-v7.3') holds, and back. A struct of an
                 older version gives an empty DatasetRuns, with the
                 warning DatasetRuns:OldVersion: its results are
                 computed again
    TXT = DatasetRuns.idText(ID)   the canonical text of an id
    ID = DatasetRuns.defaultId(FN)   run's default Id

  Errors: DatasetRuns:Canceled, DatasetRuns:NeedId (no Id, and FN
  captured a value jsonencode cannot write, e.g. a handle or another
  function), DatasetRuns:BadSource, DatasetRuns:BadStruct. Warnings:
  DatasetRuns:DatasetFailed, DatasetRuns:OldVersion, DatasetRuns:Serial.

  See also epochMatrix, epochMatrixSettings, outputsStamp,
  EphysAnalysisRunner.
```

</details>

##### DatasetRuns.defaultId

```matlab
id = defaultId(fn)
```

run's default Id: FN's text and, for an anonymous function, what it captured.

<details><summary>Help text</summary>

```text
  DatasetRuns:NeedId when a captured value cannot be written
  as JSON (a handle object, another function, ...): pass Id.
```

</details>

##### DatasetRuns.forget

```matlab
forget(obj, name, keys)
```

Drop entries: every one, NAME's, or NAME's for KEYS (empty KEYS: none).

##### DatasetRuns.fromStruct

```matlab
obj = fromStruct(s)
```

The DatasetRuns that toStruct gave S.

##### DatasetRuns.idText

```matlab
txt = idText(id)
```

The canonical text of an id: jsonencode, non-finite numbers as strings.

<details><summary>Help text</summary>

```text
  TXT = DatasetRuns.idText(ID) sorts every struct's fields
  by name, writes Inf, -Inf and NaN as the strings "Inf",
  "-Inf" and "NaN" (stringifyNonFinite) and encodes the
  result (jsonencode), so the text is the same for row and
  column vectors, for char and string, and after the id has
  been written to JSON and read back (jsondecode), as long as
  the reader gives back the same values. An id that is
  already text is encoded like any other value.
```

</details>

##### DatasetRuns.message

```matlab
m = message(obj, name, key, id)
```

The message kept with (NAME, KEY) and ID (without ID, the entry used last): why a dataset was skipped ("" for none, or when it was done).

##### DatasetRuns.run

```matlab
[values, T] = run(obj, source, keys, fn, opts)
```

FN over the datasets KEYS of SOURCE, reusing the kept values (see the class help).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `source` |  | *(required)* |  |
| `keys` |  | *(required)* |  |
| `fn` | `(1,1) function_handle` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` |  |
| `Id` |  | `[]` |  |
| `Info` |  | `[]` |  |
| `Recompute` | `(1,1) logical` | `false` |  |
| `ProgressFcn` |  | `[]` |  |
| `CheckFcn` |  | `[]` |  |
| `LogFcn` |  | `[]` |  |
| `SkipIds` | `(1,:) string` | `string.empty(1, 0)` |  |
| `ReleaseFcn` |  | `@releaseOutputs` |  |
| `StampFcn` |  | `[]` |  |
| `Workers` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |
| `LocalFcn` |  | `[]` |  |

##### DatasetRuns.status

```matlab
st = status(obj, name, keys, id, opts)
```

Per key: "current", "skipped", "old" or "" (see the class help).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |
| `keys` |  | *(required)* |  |
| `id` |  | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Stamps` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  Stamps= (text, one per key; [] = not compared): an entry of
  another stamp is "old", as run would compute it again.
```

</details>

##### DatasetRuns.toStruct

```matlab
s = toStruct(obj)
```

schema, version and entries: a struct save(..., '-v7.3') holds.

##### DatasetRuns.value

```matlab
v = value(obj, name, key, id)
```

The kept value of (NAME, KEY) and ID; without ID, the entry used last whatever its id; [] when none.
