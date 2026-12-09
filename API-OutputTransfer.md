`OutputTransfer` copies or moves datasets' output files to another folder in the background, into `<Destination>/<dataset key>`, so the destination has the raw data's folder structure. The copying runs outside MATLAB (robocopy, through a detached PowerShell engine; Windows only), so nothing waits: `add` queues a batch of files, `poll` advances the copy and `wait` polls until it ends. `EphysPipeline` makes one per run when the config's `Transfer` section is on, and the pipeline app follows it on the Run tab; a script can build one for any files. See [Pipeline configs](Pipeline-Configs) for the section and [Running pipelines from scripts](Running-Pipelines-from-Scripts) for the pipeline's side.

```matlab
X = OutputTransfer("S:\backup\EXTRACT", Method="copy", IfExists="version");
X.add("SUBJ-1/SUBJ-1_260916_110907", ["D:\out\rec\rec_extract_LFP.mat" "D:\out\rec\kilosort4"], Base="D:\out\rec");
X.close();  X.wait();       % no more batches; poll until every file is copied and verified
disp(X.table())
```

`CanRemoveFcn(src, copy)`, when set, is asked before a move removes a source (false: the source stays), and `sha256Of(src)` gives the SHA-256 the copy was checked with (`Verify="hash"`). The pipeline uses both when the [lab database](Lab-Database) is on: its moves are then checked by SHA-256, and a source goes only once its copy is recorded.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/OutputTransfer.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/OutputTransfer.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [OutputTransfer.OutputTransfer](#outputtransferoutputtransfer)
  - [OutputTransfer.add](#outputtransferadd)
  - [OutputTransfer.bytesText](#outputtransferbytestext)
  - [OutputTransfer.cancel](#outputtransfercancel)
  - [OutputTransfer.cleanKey](#outputtransfercleankey)
  - [OutputTransfer.close](#outputtransferclose)
  - [OutputTransfer.datasetFolder](#outputtransferdatasetfolder)
  - [OutputTransfer.isFullPath](#outputtransferisfullpath)
  - [OutputTransfer.poll](#outputtransferpoll)
  - [OutputTransfer.progress](#outputtransferprogress)
  - [OutputTransfer.progressText](#outputtransferprogresstext)
  - [OutputTransfer.sha256Of](#outputtransfersha256of)
  - [OutputTransfer.statusOf](#outputtransferstatusof)
  - [OutputTransfer.table](#outputtransfertable)
  - [OutputTransfer.versionFolder](#outputtransferversionfolder)
  - [OutputTransfer.wait](#outputtransferwait)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `LogFcn` | = `@(msg) fprintf('%s\n', msg)` |  | one line per batch queued and ended |
| `ProgressFcn` | = `[]` |  | ProgressFcn(info) as the copy moves (info: see progress) |
| `BatchFcn` | = `[]` |  | BatchFcn(batch) whenever a batch changes state |
| `CanRemoveFcn` | = `[]` |  | CanRemoveFcn(src, copy) -&gt; logical, before a move removes a source |
| `Destination` | `(1,1) string` = `""` | SetAccess=private | the folder the dataset folders go in |
| `Method` | `(1,1) string` = `"copy"` | SetAccess=private | "copy" \| "move" (removed here once closed) |
| `IfExists` | `(1,1) string` = `"version"` | SetAccess=private | "version" \| "overwrite" \| "skip" |
| `Verify` | `(1,1) string` = `"size"` | SetAccess=private | "size" (and time) \| "hash" (SHA-256) |
| `Batches` | `struct` = `OutputTransfer.emptyBatches()` | SetAccess=private | one per batch (fields: see newBatch) |
| `Closed` | `(1,1) logical` = `false` | SetAccess=private | close() was called: no more batches |
| `Canceled` | `(1,1) logical` = `false` | SetAccess=private | cancel() was called |
| `Message` | `(1,1) string` = `""` | SetAccess=private | what the copy engine said last |
| `Uid` | `(1,1) string` = `""` | SetAccess=private | this transfer's own id |
| `Done` |  | Dependent | closed, and every batch finished |
| `MaxGeneration` | = `3` | Constant | A file that changes while it is copied is copied again, in a batch of its own, at most this many times in all. |
| `Final` | = `["done" "failed" "canceled" "skipped"]` | Constant, Access=private |  |
| `Folders` |  | Access=private | containers.Map: lower-case key -&gt; the dataset's folder in Destination |
| `Moved` |  | Access=private | containers.Map: lower-case source folders whose OnMoved was called |
| `Job` | = `[]` | Access=private | the copy engine's job in flight |
| `Polling` | `(1,1) logical` = `false` | Access=private |  |
| `Sums` |  | Access=private | containers.Map: lower-case source path -&gt; its SHA-256 (Verify "hash") |
| `LaterNote` | = `"; removed here once the run is over"` | Constant, Access=private |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = OutputTransfer(destination, opts)`](#outputtransferoutputtransfer) | Copy or move datasets' output files to another folder, in the background. |

#### Public methods

| Method | Description |
| --- | --- |
| [`id = add(obj, key, paths, opts)`](#outputtransferadd) | Queue a batch: PATHS (files or folders) into the dataset folder of KEY. |
| [`cancel(obj)`](#outputtransfercancel) | Stop copying; what is copied stays, and a move removes nothing more. |
| [`close(obj)`](#outputtransferclose) | No more batches: nothing adds or rewrites the files now. |
| [`f = datasetFolder(obj, key)`](#outputtransferdatasetfolder) | The folder KEY's files go to: &lt;Destination&gt;/&lt;key&gt;, or its version folder. |
| [`poll(obj)`](#outputtransferpoll) | Advance the transfer, never waiting: read what the engine |
| [`info = progress(obj)`](#outputtransferprogress) | Where the transfer is: a struct for a progress display. |
| [`h = sha256Of(obj, src)`](#outputtransfersha256of) | The SHA-256 the engine took of source SRC and its copy ("" when it took none). |
| [`[status, message, folder] = statusOf(obj, key)`](#outputtransferstatusof) | One dataset's transfer, for a result row: STATUS, MESSAGE, FOLDER. |
| [`T = table(obj)`](#outputtransfertable) | One row per batch: Key, Dataset, Label, State, Message, DestDir, Files, Bytes. |
| [`wait(obj, opts)`](#outputtransferwait) | Poll until every batch has finished (and, once closed, the moves are done). |

#### Static methods

| Method | Description |
| --- | --- |
| [`s = bytesText(b)`](#outputtransferbytestext) | "1.2 GB" and the like. |
| [`key = cleanKey(key)`](#outputtransfercleankey) | A dataset key with "/" separators; an error for one that could leave the destination. |
| [`tf = isFullPath(p)`](#outputtransferisfullpath) | A drive letter and a separator, or a \\server\share path. |
| [`s = progressText(info)`](#outputtransferprogresstext) | One line for a log: how far a transfer is (progress). |
| [`f = versionFolder(destination, key, ifExists)`](#outputtransferversionfolder) | Where a new transfer would put KEY's files. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `advanceJob(obj)` | private | Read the engine's events; once its phase is over, check it. |
| `F = append(F, G)` | private, Static |  |
| `rel = below(p, base)` | private, Static | P's path below BASE ("" for BASE itself), or its name when it is not below BASE. |
| `changed(obj, i)` | private |  |
| `checkCopies(obj, i)` | private | Batch I's copies against their sources: size and time. |
| `checkWaiting(obj)` | private | Batches waiting for a sort: queued once it has ended. |
| `drainEvents(obj)` | private | Read the engine's new progress lines (whole lines only). |
| `s = emptyBatches()` | private, Static |  |
| `endJob(obj)` | private | Forget the job; its folder goes unless something failed (robocopy's logs are there). |
| `endPoll(obj)` | private |  |
| `tf = existsAt(destDir, rel)` | private, Static | Whether DESTDIR/REL is already there (a file or a folder). |
| `failFiles(obj, i)` | private | The files of batch I still to be copied are not copied. |
| `failJob(obj, why)` | private | The engine itself failed: every batch still in the job fails. |
| `finishBatch(obj, i)` | private | Batch I is copied: "done" (a copy) or "copied" (a move, |
| `finishCopyPhase(obj, stopped)` | private | Each batch of the job, once the engine has copied it. |
| `finishHashPhase(obj, stopped)` | private | Compare the SHA-256 the engine took of each source and copy. |
| `followUp(obj, i, F, why)` | private | A batch of its own for files F of batch I (their places kept), copied again. |
| `v = freeVersion(f)` | private, Static | The first of F_v2, F_v3, ... that is neither a file nor a folder ("" when none up to _v999). |
| `k = hashKey(session, name)` | private, Static |  |
| `tf = idle(obj)` | private | Nothing left to do now: every batch finished (a move's |
| `d = jobsFolder()` | private, Static | Where the job folders live: the one copySessions uses, |
| `f = joined(folder, rel)` | private, Static |  |
| `launch(obj, phase)` | private | Write the job spec for PHASE and start copy_engine.ps1 detached. |
| `[F, folders] = listFiles(b)` | private, Static | Every file of B's paths, with its place in the dataset folder (Rel). |
| `s = listText(items)` | private, Static |  |
| `makeFolder(p)` | private, Static |  |
| `tf = mayRemove(obj, src, copy)` | private | CanRemoveFcn's answer for SRC (true without one; false when it fails). |
| `n = nameOf(f)` | private, Static |  |
| `b = newBatch()` | private, Static | An empty batch: every field a batch has, in order. |
| `F = noFiles()` | private, Static |  |
| `tf = olderThan(statusFile, since)` | private, Static | Whether a sort's status file and exit marker predate SINCE: an earlier run's. |
| `p = parentOf(f)` | private, Static |  |
| `f = phaseFile(obj, phase, name)` | private |  |
| `F = pick(F, rows)` | private, Static |  |
| `S = readEngineStatus(f)` | private, Static |  |
| `removeEmptyFolders(folder)` | private, Static | FOLDER's empty subfolders, deepest first, then FOLDER if it is empty. |
| `removeMoved(obj)` | private | The files a move copied go from here (the transfer is closed). |
| `report(obj)` | private |  |
| `F = restat(F)` | private, Static | F with the size and time its sources have now (NaN for one that is gone). |
| `tf = sameFile(bytes, time, bytes0, time0)` | private, Static | The size and the time (to 2 s) are those listed. |
| `say(obj, b, msg, what)` | private | One log line about batch B. |
| `sendCancel(obj)` | private |  |
| `setState(obj, i, state, message)` | private |  |
| `b = sizeOf(paths)` | private, Static | The bytes of PATHS (folders without their hidden subfolders), for progress. |
| `startJob(obj)` | private | List the queued batches' files and hand them to the engine as one job. |
| `S = statAt(destDir, rel)` | private, Static | Size and time of DESTDIR/REL (NaN where there is no file), one listing per folder. |
| `st = states(obj)` | private |  |
| `sub = subfolders(folder)` | private, Static | Every subfolder of FOLDER, one listing each; a hidden one (phy's caches) is listed |
| `sweep(obj)` | private | Once closed, each batch copied before is looked at once |
| `tf = taken(p)` | private, Static | P is a file, or a folder that holds anything. |
| `b = usableBytes(p)` | private, Static | Free space at P, or its nearest existing parent (Inf when unknown). |
| `watchHeartbeat(obj)` | private | How long the engine has not beaten, in MATLAB's own |

#### Method details

##### OutputTransfer.OutputTransfer

```matlab
obj = OutputTransfer(destination, opts)
```

Copy or move datasets' output files to another folder, in the background.

Source: [pipeline/OutputTransfer.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/OutputTransfer.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `destination` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Method` | `(1,1) string` | `"copy"` | `mustBeMember(opts.Method, ["copy" "move"])` |
| `IfExists` | `(1,1) string` | `"version"` | `mustBeMember(opts.IfExists, ["version" "overwrite" "skip"])` |
| `Verify` | `(1,1) string` | `"size"` | `mustBeMember(opts.Verify, ["size" "hash"])` |
| `LogFcn` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  An OutputTransfer puts each dataset's files in <Destination>/<key>,
  where KEY is the dataset's folder below the project root
  (subject/session), so the destination has the raw data's folder
  structure. The files are copied outside MATLAB by copy_engine.ps1
  (robocopy, as copySessions copies sessions), one job at a time, so
  nothing waits for them: add() queues a batch of files, poll()
  advances the copy without waiting, wait() polls until it is over.
  EphysPipeline makes one per run when its Transfer section is on
  (EphysPipeline.run); the app follows it on its Run tab.

    X = OutputTransfer("S:\backup\EXTRACT", Method="copy", IfExists="version");
    X.add("SUBJ-1/SUBJ-1_260916_110907", ["D:\out\rec\rec_extract_LFP.mat" "D:\out\rec\kilosort4"], ...
        Base="D:\out\rec", Dataset="rec", Label="outputs");
    X.close();            % no more batches
    X.wait();             % poll until every batch is finished
    disp(X.table())

  Where the files go. A file below BASE (the dataset's output folder)
  keeps its path below it (<Destination>/<key>/kilosort4/params.py);
  one that is not keeps its name only. A folder is copied whole, with
  its subfolders but without hidden ones (phy's .phy cache). The
  files are listed when their batch starts, and only those are copied.

  IfExists, for the dataset's folder <Destination>/<key>:
    "version"    (default) when the folder already holds anything,
                 this transfer puts the dataset's files in a new
                 version folder instead, <key>_v2 (_v3, ...: the first
                 free one), so the earlier copy stays as it is and the
                 new one stays whole. Decided once per dataset, at its
                 first batch: its later batches go to the same folder
    "overwrite"  files already there are replaced (robocopy leaves a
                 file that has the size and time of its source)
    "skip"       files already there are left as they are; only the
                 missing ones are copied
  Files in the folder that the transfer does not copy are never
  touched.

  Method "move" copies, verifies, then removes the copied files here,
  but only once the transfer is closed (close: nothing adds or
  rewrites them any more; EphysPipeline closes it when the run ends),
  and only a file that has not changed since it was copied. Paths
  given as Keep= are copied and never removed. Once a folder given
  whole holds none of the files a transfer copies (hidden ones may
  stay), its empty subfolders go and the batch's OnMoved(folder,
  newFolder) is called (EphysPipeline records a moved sort folder as
  the dataset's sorting folder).

  Verification: once a job is copied, every file must have its
  source's size and modified time (to 2 s); with Verify="hash" the
  engine then takes the SHA-256 of each source and copy, which must
  match. A batch with a file that fails is "failed" and keeps what
  was copied. A file whose source changed while it was copied (or,
  for a batch copied before close(), has changed or appeared in a
  folder since) is copied again in a batch of its own, at most
  MaxGeneration times in all.

  A batch with WaitFor= (the status file of a background sort run,
  EphysDataset.sortRunState) waits until that sort has ended; a status
  file older than Since= is an earlier run's. A sort that failed or
  was stopped skips its batch.

  Batch states: "waiting" (for its sort), "queued", "copying",
  "verifying" (SHA-256), "copied" (a move whose files go once the
  transfer is closed), "done", "failed", "canceled", "skipped".

  Properties
    Destination, Method, IfExists, Verify   as constructed
    Batches      one struct per batch (fields: see newBatch)
    Closed       close() was called: no more batches
    Canceled    cancel() was called
    Done         closed, and every batch has finished
    LogFcn       @(msg), one line per batch queued and ended
    ProgressFcn  @(info) as the copy moves (info: see progress)
    BatchFcn     @(batch) whenever a batch changes state
    CanRemoveFcn @(src, copy) -> logical, asked before a move removes
                 a source (false: it stays here); the lab database
                 uses it so no file goes before its copy is recorded
    Uid          this transfer's own id (a uuid)

  sha256Of(src) is the SHA-256 the engine took of a file it copied
  with Verify="hash" (source and copy alike), "" otherwise.

  Methods: add, poll, close, cancel, wait, progress, statusOf, table,
  datasetFolder; static versionFolder (where a new transfer would put
  a dataset, for a plan). Windows only (robocopy, PowerShell): see
  platformSupport("copy").

  See also EphysPipeline.run, copySessions, copy_engine.ps1.

Constructor:
  A transfer into DESTINATION (a full path; created when needed).
```

</details>

##### OutputTransfer.add

```matlab
id = add(obj, key, paths, opts)
```

Queue a batch: PATHS (files or folders) into the dataset folder of KEY.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `key` | `(1,1) string` | *(required)* |  |
| `paths` | `(1,:) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Base` | `(1,1) string` | `""` |  |
| `Dataset` | `(1,1) string` | `""` |  |
| `Label` | `(1,1) string` | `""` |  |
| `Keep` | `(1,:) string` | `string.empty(1, 0)` |  |
| `WaitFor` | `(1,1) string` | `""` |  |
| `Since` | `(1,1) datetime` | `datetime('now')` |  |
| `OnMoved` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ID = X.add(KEY, PATHS, Base=, Dataset=, Label=, Keep=,
  WaitFor=, Since=, OnMoved=) returns the batch's Id. KEY is
  the dataset's folder below the project root ("subj/session",
  either separator); BASE the dataset's output folder (the
  files' paths below it are kept); DATASET and LABEL name the
  batch in messages; KEEP lists the paths a move copies but
  never removes; WAITFOR is a background sort's status file to
  wait for, SINCE when that sort was started (default now);
  ONMOVED is called as ONMOVED(folder, newFolder) for each
  folder of PATHS once a move has taken its files, and may
  return a note for the batch's message. Paths that are not
  there when the batch starts are left out.
```

</details>

##### OutputTransfer.bytesText

```matlab
s = bytesText(b)
```

"1.2 GB" and the like.

##### OutputTransfer.cancel

```matlab
cancel(obj)
```

Stop copying; what is copied stays, and a move removes nothing more.

<details><summary>Help text</summary>

```text
  The job in flight stops between files (what it copied
  stays), the batches not started are "canceled", and a move
  removes nothing more. A canceled transfer is closed.
```

</details>

##### OutputTransfer.cleanKey

```matlab
key = cleanKey(key)
```

A dataset key with "/" separators; an error for one that could leave the destination.

##### OutputTransfer.close

```matlab
close(obj)
```

No more batches: nothing adds or rewrites the files now.

<details><summary>Help text</summary>

```text
  A move removes what it copied from here on, and each batch
  copied before is looked at once more (files changed or added
  since are copied in a batch of their own).
```

</details>

##### OutputTransfer.datasetFolder

```matlab
f = datasetFolder(obj, key)
```

The folder KEY's files go to: &lt;Destination&gt;/&lt;key&gt;, or its version folder.

<details><summary>Help text</summary>

```text
  Decided at the first call for KEY and kept (see IfExists).
```

</details>

##### OutputTransfer.isFullPath

```matlab
tf = isFullPath(p)
```

A drive letter and a separator, or a \\server\share path.

##### OutputTransfer.poll

```matlab
poll(obj)
```

Advance the transfer, never waiting: read what the engine

<details><summary>Help text</summary>

```text
  reported, check a job once it is over, queue the batches whose
  sort has ended, start the next job and, once closed, look at
  the batches copied before and remove what a move copied.
```

</details>

##### OutputTransfer.progress

```matlab
info = progress(obj)
```

Where the transfer is: a struct for a progress display.

<details><summary>Help text</summary>

```text
  Fraction (0 to 1, of the bytes of every batch not waiting,
  canceled or skipped; a SHA-256 pass counts as two more
  reads), BytesDone / BytesTotal (copied so far / to copy),
  Batches ([finished total]), Waiting (batches waiting for a
  sort), Failed, Phase ("copying", "verifying", "waiting",
  "idle" or "done"), Current ("<key>: <label>" of the batch in
  flight, "" for none) and Message (what the engine said last).
```

</details>

##### OutputTransfer.progressText

```matlab
s = progressText(info)
```

One line for a log: how far a transfer is (progress).

##### OutputTransfer.sha256Of

```matlab
h = sha256Of(obj, src)
```

The SHA-256 the engine took of source SRC and its copy ("" when it took none).

##### OutputTransfer.statusOf

```matlab
[status, message, folder] = statusOf(obj, key)
```

One dataset's transfer, for a result row: STATUS, MESSAGE, FOLDER.

<details><summary>Help text</summary>

```text
  STATUS is "waiting" (for a sort), "queued", "copying",
  "copied" (a move whose files go once the run is over),
  "done", "error" (a batch failed), "canceled" or "skipped";
  "" when KEY has no batch. FOLDER is the dataset's folder in
  the destination.
```

</details>

##### OutputTransfer.table

```matlab
T = table(obj)
```

One row per batch: Key, Dataset, Label, State, Message, DestDir, Files, Bytes.

##### OutputTransfer.versionFolder

```matlab
f = versionFolder(destination, key, ifExists)
```

Where a new transfer would put KEY's files.

<details><summary>Help text</summary>

```text
  F = OutputTransfer.versionFolder(DESTINATION, KEY, IFEXISTS):
  <DESTINATION>/<KEY>, or with IFEXISTS "version" and that folder
  holding anything, its first free version folder (<KEY>_v2,
  _v3, ...; "" when there is none up to _v999). It only looks.
```

</details>

##### OutputTransfer.wait

```matlab
wait(obj, opts)
```

Poll until every batch has finished (and, once closed, the moves are done).

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `LogEvery` | `(1,1) double` | `30` |  |
| `Timeout` | `(1,1) double` | `Inf` |  |

<details><summary>Help text</summary>

```text
  X.wait(LogEvery=30) logs where the transfer is every LogEvery
  seconds (Inf: never). A batch waiting for a background sort
  waits for it. X.wait(Timeout=T) gives up after T seconds
  (OutputTransfer:Timeout; the transfer goes on when polled).
```

</details>
