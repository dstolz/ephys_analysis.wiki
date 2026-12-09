`RunLock` keeps a small lock file next to a dataset's outputs while a session works on it, so a second session (another MATLAB on this machine, or another machine on the same share) does not write the same files at the same time. The pipeline takes a **run** lock (`<Name>_run.lock.json`) on every selected dataset for the whole of a run that writes outputs (the steps that write skip a dataset another session holds), and the sorters take a **sort** lock (`<Name>_sort.lock.json`) before they write the `.bin`. A lock whose session is gone (its process ended, or its heartbeat stopped) is stale and is replaced. A script that writes a dataset's outputs itself can ask first:

```matlab
[held, info] = RunLock.heldElsewhere(ds);
if held
    disp(RunLock.describe(info))   % in use by another session (HOST, since ...)
else
    RunLock.acquire(ds, "run", "my script");
    % ... write the outputs ...
    RunLock.release(ds, "run");
end
```

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/RunLock.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/RunLock.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [RunLock.RunLock](#runlockrunlock)
  - [RunLock.acquire](#runlockacquire)
  - [RunLock.describe](#runlockdescribe)
  - [RunLock.file](#runlockfile)
  - [RunLock.heldElsewhere](#runlockheldelsewhere)
  - [RunLock.pidAlive](#runlockpidalive)
  - [RunLock.read](#runlockread)
  - [RunLock.release](#runlockrelease)
  - [RunLock.releaseEnded](#runlockreleaseended)
  - [RunLock.setStatusFile](#runlocksetstatusfile)
  - [RunLock.touch](#runlocktouch)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Kinds` | = `["run" "sort"]` | Constant |  |
| `StaleSeconds` | = `600` | Constant | a run lock on another host, silent this long, is stale |
| `SortStaleSeconds` | = `1800` | Constant | a sort lock on another host, silent this long, is stale |
| `RefreshSeconds` | = `20` | Constant | touch writes the heartbeat at most this often per lock |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = RunLock()`](#runlockrunlock) | A lock file per dataset that tells another session it is in use. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`info = acquire(d, kind, what, opts)`](#runlockacquire) | Take dataset D's lock of KIND; RunLock:Held when another process has a live one. |
| [`s = describe(info)`](#runlockdescribe) | "in use by another session (HOST, since T): WHAT" for the lock INFO. |
| [`f = file(d, kind)`](#runlockfile) | The lock file of dataset D for KIND ("run" or "sort"). |
| [`[held, info] = heldElsewhere(d, kinds)`](#runlockheldelsewhere) | Whether another process holds a live lock on dataset D. |
| [`tf = pidAlive(pid)`](#runlockpidalive) | Whether process PID exists on this machine. |
| [`info = read(d, kind)`](#runlockread) | The lock of dataset D for KIND as a struct, [] when there is none or it is unreadable. |
| [`release(d, kind)`](#runlockrelease) | Delete this process's lock of KIND on D (another process's is left). |
| [`releaseEnded(d)`](#runlockreleaseended) | Delete D's sort lock when the run it records has ended, whoever took it. |
| [`setStatusFile(d, statusFile)`](#runlocksetstatusfile) | Record the status file of the sort run in this process's sort lock on D. |
| [`touch(d, kind)`](#runlocktouch) | Refresh the heartbeat of this process's lock on D (at most every RefreshSeconds). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `kind = checkKind(kind)` | private, Static |  |
| `t = epoch()` | private, Static | Seconds since 1970-01-01 UTC, now. |
| `h = hostName()` | private, Static | This machine's name. |
| `tf = isLive(info)` | private, Static | Whether the lock INFO of another process is still held (see the class help). |
| `tf = isOurs(info)` | private, Static |  |
| `a = logAge(statusFile)` | private, Static | Seconds since the log beside STATUSFILE was last written, Inf without one. |
| `put(d, info)` | private, Static |  |

#### Method details

##### RunLock.RunLock

```matlab
obj = RunLock()
```

A lock file per dataset that tells another session it is in use.

Source: [pipeline/RunLock.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/RunLock.m)

<details><summary>Help text</summary>

```text
  The pipeline writes a dataset's outputs (the .bin, the extracts, the
  detections, the sort) for hours, and two sessions - two MATLABs on
  this machine, or two machines on one share - that write the same
  files corrupt each other. RunLock keeps a small JSON file next to
  the dataset's outputs for the time a session works on it, and every
  writer asks first.

  Two kinds, two files in the dataset's output folder:
    "run"   <Name>_run.lock.json   a pipeline run (EphysPipeline.run
            takes one for each selected dataset for the whole run and
            refreshes its heartbeat as the run reports progress)
    "sort"  <Name>_sort.lock.json  a sort run (runKilosort and
            runSpikeInterface take it before the .bin is written;
            launchSorting records the run's status file in it). A
            blocking run gives it up when the sort ends. A background
            sort outlives the session that started it, so its lock
            stays until the status file says the run ended.

  Each file holds kind, host, pid, user, what (a sentence for the
  message), run_id, started, heartbeat, heartbeat_epoch and, for a
  sort, status_file. A lock is live while
    a run lock on this host: its process (pid) is alive;
    a run lock on another host: its heartbeat is less than
      StaleSeconds old;
    a sort lock on this host: the run is going (EphysDataset.
      sortRunState "running" with a process left, sortRunProcesses),
      or, before the run has a status file, the process that took it
      is alive;
    a sort lock on another host: the run is going and its log or the
      lock was written less than SortStaleSeconds ago.
  A lock that is not live is stale: heldElsewhere does not see it and
  acquire replaces it. A lock of this MATLAB process is never "held
  elsewhere".

  Example
    [held, info] = RunLock.heldElsewhere(ds);
    if held; disp(RunLock.describe(info)); end   % in use by another session (HOST, since ...)

  See also EphysPipeline.run, EphysDataset.runKilosort, EphysDataset.launchSorting.
```

</details>

##### RunLock.acquire

```matlab
info = acquire(d, kind, what, opts)
```

Take dataset D's lock of KIND; RunLock:Held when another process has a live one.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `d` | `(1,1) EphysDataset` | *(required)* |  |
| `kind` | `(1,1) string` | *(required)* |  |
| `what` | `(1,1) string` | `""` |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `RunId` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  INFO = RunLock.acquire(D, KIND, WHAT, RunId=...): WHAT is the
  sentence the other session reads ("pipeline run 'name'"). A
  stale lock, or one of this process, is replaced.
```

</details>

##### RunLock.describe

```matlab
s = describe(info)
```

"in use by another session (HOST, since T): WHAT" for the lock INFO.

##### RunLock.file

```matlab
f = file(d, kind)
```

The lock file of dataset D for KIND ("run" or "sort").

##### RunLock.heldElsewhere

```matlab
[held, info] = heldElsewhere(d, kinds)
```

Whether another process holds a live lock on dataset D.

<details><summary>Help text</summary>

```text
  [HELD, INFO] = RunLock.heldElsewhere(D) looks at both kinds
  (KINDS restricts it). INFO is the first live lock of another
  process (see describe), [] when HELD is false.
```

</details>

##### RunLock.pidAlive

```matlab
tf = pidAlive(pid)
```

Whether process PID exists on this machine.

<details><summary>Help text</summary>

```text
  RunLock.pidAlive(PID) is false for NaN or 0. A lock's holder is
  checked with it, and so is the hidden MATLAB of a precompute
  job (SessionPrecompute.poll).
```

</details>

##### RunLock.read

```matlab
info = read(d, kind)
```

The lock of dataset D for KIND as a struct, [] when there is none or it is unreadable.

##### RunLock.release

```matlab
release(d, kind)
```

Delete this process's lock of KIND on D (another process's is left).

##### RunLock.releaseEnded

```matlab
releaseEnded(d)
```

Delete D's sort lock when the run it records has ended, whoever took it.

##### RunLock.setStatusFile

```matlab
setStatusFile(d, statusFile)
```

Record the status file of the sort run in this process's sort lock on D.

##### RunLock.touch

```matlab
touch(d, kind)
```

Refresh the heartbeat of this process's lock on D (at most every RefreshSeconds).
