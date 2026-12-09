`SessionPrecompute` does the slow work of copied sessions before anyone curates them: it reads the digital lines the Trials tab pairs, fits the ICA model, runs the artifact detection behind the Artifacts tab's **Detect / Preview** and builds the envelope its strip and the Visualize tab draw. Each result is kept beside the dataset's outputs and reused while what made it is unchanged. The [Copy tab](Copy-Tab#precompute-for-curation) and the scheduled copy ([CopySchedule](API-CopySchedule)) start it after a copy; a script can run it on any session folders, here (`run`) or in a hidden MATLAB (`start`, `poll`, `cancel`).

Source: [pipeline/SessionPrecompute.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SessionPrecompute.m).

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/SessionPrecompute.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SessionPrecompute.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Method details](#method-details)
  - [SessionPrecompute.SessionPrecompute](#sessionprecomputesessionprecompute)
  - [SessionPrecompute.anyFailed](#sessionprecomputeanyfailed)
  - [SessionPrecompute.cancel](#sessionprecomputecancel)
  - [SessionPrecompute.columns](#sessionprecomputecolumns)
  - [SessionPrecompute.countText](#sessionprecomputecounttext)
  - [SessionPrecompute.jobsFolder](#sessionprecomputejobsfolder)
  - [SessionPrecompute.labelsOf](#sessionprecomputelabelsof)
  - [SessionPrecompute.normalizeSteps](#sessionprecomputenormalizesteps)
  - [SessionPrecompute.poll](#sessionprecomputepoll)
  - [SessionPrecompute.resultLines](#sessionprecomputeresultlines)
  - [SessionPrecompute.resultsTable](#sessionprecomputeresultstable)
  - [SessionPrecompute.run](#sessionprecomputerun)
  - [SessionPrecompute.runJob](#sessionprecomputerunjob)
  - [SessionPrecompute.start](#sessionprecomputestart)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Steps` | = `["pairing" "ica" "artifacts" "envelope"]` | Constant |  |
| `StepLabels` | = `["trial pairing" "ICA fit" "artifact detection" "overview envelope"]` | Constant | The steps in words, as the app and the logs name them. |
| `Statuses` | = `["computed" "ready" "skipped" "waiting" "failed" "not reached"]` | Constant | What a step's column of run's table can say. |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = SessionPrecompute()`](#sessionprecomputesessionprecompute) | Do the slow work of copied sessions before anyone curates them. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`tf = anyFailed(R)`](#sessionprecomputeanyfailed) | Whether a step of run's table R failed. |
| [`cancel(job)`](#sessionprecomputecancel) | Ask the job to stop at its next progress report (it says "canceled" once it has). |
| [`c = columns()`](#sessionprecomputecolumns) | run's table's step columns, in the order of Steps. |
| [`t = countText(R)`](#sessionprecomputecounttext) | "2 dataset(s): 5 computed, 3 ready, 1 failed" for run's table. |
| [`f = jobsFolder()`](#sessionprecomputejobsfolder) | %LOCALAPPDATA%\ephys_analysis\precompute_jobs (tempdir without LOCALAPPDATA). |
| [`labels = labelsOf(steps)`](#sessionprecomputelabelsof) | The steps in words: "ICA fit", "artifact detection", ... |
| [`steps = normalizeSteps(steps)`](#sessionprecomputenormalizesteps) | STEPS as a row of Steps, in their order; errors on an unknown one. |
| [`job = poll(job)`](#sessionprecomputepoll) | JOB as its status file says it now stands; Done once it is over (or its MATLAB is gone). |
| [`lines = resultLines(R)`](#sessionprecomputeresultlines) | One line per dataset of run's table that is not simply ready. |
| [`R = resultsTable(x)`](#sessionprecomputeresultstable) | run's table again from its rows as a JSON file keeps them (table2struct, jsondecode). |
| [`R = run(folders, opts)`](#sessionprecomputerun) | Precompute the steps for the sessions in FOLDERS, in this MATLAB (see the class help). |
| [`code = runJob(file)`](#sessionprecomputerunjob) | A hidden MATLAB's work (start): returns its exit code (0 done or canceled, 1 failed). |
| [`job = start(folders, opts)`](#sessionprecomputestart) | Run the precompute in a hidden MATLAB; returns at once with the job (see the class help). |

#### Method details

##### SessionPrecompute.SessionPrecompute

```matlab
obj = SessionPrecompute()
```

Do the slow work of copied sessions before anyone curates them.

Source: [pipeline/SessionPrecompute.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SessionPrecompute.m)

<details><summary>Help text</summary>

```text
  Curation in EphysPipelineApp waits for a few slow things: the digital
  lines read before the Trials tab pairs the trials, the ICA model fitted
  before the ICA components window opens, the artifact detection behind
  the Artifacts tab's Detect / Preview and the envelope the strip under
  its plot (and the Visualize tab) draws. Each is kept in a file next to
  the dataset's outputs and reused while what made it is unchanged, so it
  can be done ahead of time: right after a copy, by the scheduled copy
  (CopySchedule) or after Copy selected on the Copy tab.

    R = SessionPrecompute.run(folders, Config="my_pipeline.json");
    R = SessionPrecompute.run(folders, Config=cfg, Steps=["pairing" "ica"]);

    job = SessionPrecompute.start(folders, Config=file);  % in a hidden MATLAB
    job = SessionPrecompute.poll(job);                     % until job.Done
    SessionPrecompute.cancel(job);                         % stop it

  FOLDERS are session folders as copySessions makes them
  (<DestRoot>/<Subject>/<recording folder name>); each recording found in
  one (an Open Ephys session can hold several) is a dataset, with the
  pipeline config's settings applied as a pipeline run applies them
  (Config: an EphysPipelineConfig, or the file of one). Use the config
  you curate with: every file is kept with what made it, and a file
  made with other settings is made again when the app needs it. The
  datasets are worked on in the order given, every step of one before
  the next.

  Steps (Steps, default all, in this order)
    pairing    the digital lines read once and kept (<Name>_events.mat,
               EphysDataset.digitalEvents) for a dataset with a trial
               source (an Epsych2 session, or a TDT block's epocs); with
               Behavior.AutoApprove its trials are paired and a pairing
               whose counts match without cuts is approved
               (EphysDataset.autoApproveTrialPairing), as the Trials
               tab's Prefetch does. A pairing that needs a person is
               left for the Trials tab, unrecorded.
    ica        with ICA.Enabled, the bad channels settled
               (prepareBadChannels) and the ICA model fitted
               (prepareICA, <Name>_ica.mat). With ICA.Selection "auto"
               the suggested components are chosen; with "manual" they
               are left for the ICA components window.
    artifacts  the automatic artifact detection of the config's
               Artifacts, Reference and ICA settings, as the pipeline's
               artifacts step runs it (EphysPipeline.artifactIntervalsFor),
               kept in <Name>_artifacts.json with its per-channel counts,
               whatever Artifacts.Enabled and CacheIntervals say: the
               Artifacts tab shows it at once while its settings are
               the same (EphysPipeline.cachedDetection), and a pipeline
               run with detection on takes it. The reference channels
               and the bad channels are settled first, and the ICA model
               fitted when ICA is on; with ICA on and the components not
               chosen yet (Selection "manual") the detection waits, as a
               run would: once they are chosen, the next precompute of
               the session detects.
    envelope   the envelope of the recording as stored
               (<Name>_envelope_recording.dat, EphysTraceEnvelope), the
               signal of the strip under the Artifacts tab's plot and of
               the Visualize tab's overview; then, with ICA on and the
               dataset's ICA model there (fitted by the ica step, or
               kept in <Name>_ica.mat for these settings: it is never
               fitted here), the envelope of its components' activity
               (<Name>_envelope_components.dat,
               EphysTraceSource.components), the lines of that strip
               that show where ICA is active. Without a model that one
               waits (Message says so) for a later precompute or the
               app; with ICA off it is not made. The step's column is
               "computed" when either was built, "ready" when both
               were current.
  With Reference.LocalAutoAssign a dataset without a local reference
  first takes its probe's default, as on a scan or a run
  (EphysPipeline.assignLocalReferenceDefaults); with Project.AutoTag a
  dataset seen for the first time takes Project.NewDatasetTags, as on a
  scan.

  What is already current is only checked, which takes seconds, so the
  same sessions can be passed again: the scheduled copy passes every
  copied session of its days on each run. A dataset that another
  session is running the pipeline on (RunLock) is left alone. While
  a dataset is worked on, this session holds its run lock.

  Options of run
    Config       EphysPipelineConfig, or the file of one (required)
    Steps        string array of Steps (default all)
    UseParallel  false (default): one chunk at a time. true: artifact
                 detection on the config's process pool (its Parallel
                 section), as a pipeline run does
    Deadline     datetime after which no step is started (default NaT:
                 none); a step that has started finishes, and the steps
                 not started are "not reached"
    LogFcn       f(message), one line per event (default: print)
    ProgressFcn  f(fraction, message, info): fraction of the whole call;
                 INFO has Index, Count (the dataset, of all), Dataset,
                 Step
    CancelFcn    f() returning true to stop: the step under way stops
                 (what it was writing is not kept) and the rest are
                 "not reached"
    DoneFcn      f(row) with each dataset's row of R as it is done
                 (a hidden job reports it at once, so the app can read
                 that dataset's manifest again while the rest go on)

  R is a table, one row per dataset (or per folder without one):
  Session (the folder given), Dataset, a column per step (Pairing, ICA,
  Artifacts, Envelope) and Message. A step's column is one of
    computed     done now
    ready        already current: nothing to do
    skipped      does not apply (no trial source, ICA off, no
                 recording, the dataset in use elsewhere: see Message)
    waiting      artifact detection waits for the ICA components
    failed       see Message
    not reached  the Deadline passed, or CancelFcn stopped the call
  and "" for a step not asked for.

  In a hidden MATLAB. start launches MATLAB -batch, at below-normal
  priority and without a window, on a job folder under
  %LOCALAPPDATA%\ephys_analysis\precompute_jobs, and returns at once:
  the app keeps working while it runs. job.json holds what to do,
  status.json what the job has done so far (State "starting" |
  "running" | "done" | "failed" | "canceled", Fraction, Message,
  Results), log.txt its log and matlab.log MATLAB's output. poll reads
  them (Done once the job is over, or its MATLAB is gone; Results
  grows as each dataset is done); cancel asks it to stop at its next
  progress report. The job runs on if the app closes.

  See also CopySchedule, copySessions, EphysPipeline, RunLock.
```

</details>

##### SessionPrecompute.anyFailed

```matlab
tf = anyFailed(R)
```

Whether a step of run's table R failed.

##### SessionPrecompute.cancel

```matlab
cancel(job)
```

Ask the job to stop at its next progress report (it says "canceled" once it has).

##### SessionPrecompute.columns

```matlab
c = columns()
```

run's table's step columns, in the order of Steps.

##### SessionPrecompute.countText

```matlab
t = countText(R)
```

"2 dataset(s): 5 computed, 3 ready, 1 failed" for run's table.

##### SessionPrecompute.jobsFolder

```matlab
f = jobsFolder()
```

%LOCALAPPDATA%\ephys_analysis\precompute_jobs (tempdir without LOCALAPPDATA).

##### SessionPrecompute.labelsOf

```matlab
labels = labelsOf(steps)
```

The steps in words: "ICA fit", "artifact detection", ...

##### SessionPrecompute.normalizeSteps

```matlab
steps = normalizeSteps(steps)
```

STEPS as a row of Steps, in their order; errors on an unknown one.

<details><summary>Help text</summary>

```text
  Takes a string array, a cell of char, or one string of names
  separated by commas, semicolons or spaces; "" or [] is none.
```

</details>

##### SessionPrecompute.poll

```matlab
job = poll(job)
```

JOB as its status file says it now stands; Done once it is over (or its MATLAB is gone).

##### SessionPrecompute.resultLines

```matlab
lines = resultLines(R)
```

One line per dataset of run's table that is not simply ready.

<details><summary>Help text</summary>

```text
  "Name: ICA fit computed, artifact detection waiting (...)":
  what each step did, and the Message.
```

</details>

##### SessionPrecompute.resultsTable

```matlab
R = resultsTable(x)
```

run's table again from its rows as a JSON file keeps them (table2struct, jsondecode).

<details><summary>Help text</summary>

```text
  An empty table for [] or for rows that are not run's.
```

</details>

##### SessionPrecompute.run

```matlab
R = run(folders, opts)
```

Precompute the steps for the sessions in FOLDERS, in this MATLAB (see the class help).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folders` | `(1,:) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Config` |  | `[]` |  |
| `Steps` |  | `SessionPrecompute.Steps` |  |
| `UseParallel` | `(1,1) logical` | `false` |  |
| `Deadline` | `(1,1) datetime` | `NaT` |  |
| `LogFcn` |  | `[]` |  |
| `ProgressFcn` |  | `[]` |  |
| `CancelFcn` |  | `[]` |  |
| `DoneFcn` |  | `[]` |  |

##### SessionPrecompute.runJob

```matlab
code = runJob(file)
```

A hidden MATLAB's work (start): returns its exit code (0 done or canceled, 1 failed).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

##### SessionPrecompute.start

```matlab
job = start(folders, opts)
```

Run the precompute in a hidden MATLAB; returns at once with the job (see the class help).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folders` | `(1,:) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Config` | `(1,1) string` | `""` |  |
| `Steps` |  | `SessionPrecompute.Steps` |  |
| `UseParallel` | `(1,1) logical` | `false` |  |
| `Deadline` | `(1,1) datetime` | `NaT` |  |

<details><summary>Help text</summary>

```text
  JOB has Dir, Pid, Started, StatusFile, CancelFile, LogFile,
  Folders and the fields poll updates: State, Fraction,
  Message, Results (run's table), Done. Options: Config (the
  config's file: the hidden MATLAB reads it), Steps,
  UseParallel, Deadline, as for run.
```

</details>
