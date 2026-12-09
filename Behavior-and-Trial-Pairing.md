Behavior comes from [Epsych2](https://github.com/dstolz/epsych2), which saves one `.mat` per session. The pipeline associates a session with its recording, pairs each trial with an interval of a digital line, and writes both into `<Name>_behavior.mat`. A TDT block without a session can take its trials from its epocs instead ([below](#tdt-epocs-as-trials)), and new digital lines can be cut from a line's intervals in the trials that meet conditions ([derived events](#derived-events)). This page covers that from a script. The interactive side is the [Trials tab](Trials-Tab).

<!-- toc -->
**Contents**

- [Epsych2 session files](#epsych2-session-files)
- [Associating a session with a recording](#associating-a-session-with-a-recording)
- [Digital lines and polarity](#digital-lines-and-polarity)
- [Pairing trials with the trial line](#pairing-trials-with-the-trial-line)
- [On a dataset](#on-a-dataset)
- [Derived events](#derived-events)
- [TDT epocs as trials](#tdt-epocs-as-trials)
- [Writing the behavior file](#writing-the-behavior-file)
- [A complete script](#a-complete-script)
- [Related](#related)

<!-- /toc -->

## Epsych2 session files

A session file holds two variables, and no Epsych2 code is needed to read them:

- `Data`: a struct array, one element per completed trial, with one field per readable parameter plus `TrialIndex`, `TrialID`, `computerTimestamp` and `isTest`;
- `Info`: the session snapshot (subject, start time, protocol, trial table, …).

```matlab
[trials, info, meta] = readEpsychSession("D:\EPHYS\...\SUBJ-ID-1255_260908T103844.mat");
trials                     % table, one row per trial (values as saved; response codes stay raw bit masks)
meta.subject, meta.startTime, meta.nTrials, meta.responseCodeField

m = epsychSessionMeta(file);                 % the cheap summary: only Info is read
T = findEpsychSessions("D:\EPHYS\sessions"); % table: File, Stem, Subject, StartTime, NTrials, ...
```

The response code stays a raw bit mask. `respCodeBits` names the bits (`Hit` 1, `Miss` 2, `CR` 4, `FA` 8, `Abort` 16, `Reward` 32, `Punish` 64, `NoResponse` 128, `Response` 256), and the trial filters of the analysis and of derived events use the same words:

```matlab
bits = respCodeBits();
isHit = bitand(trials.(meta.responseCodeField), bits.Hit) > 0;   % meta.responseCodeField: "RespCode" or "ResponseCode"
```

## Associating a session with a recording

```matlab
ds = EphysDataset("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949");
match = matchEpsychSession(T, ds, Match="prefix-then-time", MaxStartOffsetMin=30);
if match.file ~= "" && ~match.ambiguous
    ds.BehaviorFile = match.file;
    ds.writeManifest();       % the association is per-recording state
end
```

| Rule | Matches when |
| --- | --- |
| `"prefix"` | the recording folder name, or one of its files, starts with the session file's name. That is how Epsych2 names Intan RHX recordings when it controls the recorder. The longest match wins; a tie is `ambiguous` |
| `"time"` | the session whose start time is nearest the recording's acquisition date, within `MaxStartOffsetMin` |
| `"prefix-then-time"` | prefix first, then time (the default) |

`match` carries `file`, `method`, `candidates`, `ambiguous` and `reason`. In a pipeline run, the `behavior` step does this for every selected dataset that has no session yet (all of them with `Behavior.Overwrite`), searching `Behavior.SearchDirs` ([Project tab](Project-Tab#behavior-epsych2-sessions)). An association is kept while its file is not there (the step reports `behavior file missing` and pairs nothing). With `Behavior.Search` off (it is on by default), no folder is searched and nothing is matched: only the sessions already associated, by hand or by a scan, are paired and written, and a dataset without one is reported `no session`.

A session that sits in the recording folder itself needs no matching. `ds.associateFolderBehavior()` sets `BehaviorFile` when none is associated and the folder holds exactly one Epsych2 session file at its top level. A recorded association is kept, even while its file is not there. With none or several it changes nothing; several warn (`EphysDataset:associateFolderBehavior:SeveralBehaviorFiles`) and name the files. `EphysProject.refresh` calls it for every dataset, so sessions copied by the [Copy tab](Copy-Tab) (which puts the ePsych file in the session folder) are associated by a scan alone.

**Stitched sessions.** When Epsych2 was restarted during one recording, `stitchEpsychSessions` joins the session files into one, in chronological order:

```matlab
files = ["...\SUBJ-ID-1255_260916T101500.mat" "...\SUBJ-ID-1255_260916T104230.mat"];
[Data, Info] = stitchEpsychSessions(files, OutFile=fullfile(recFolder, "SUBJ-ID-1255_260916T101500_stitched.mat"));
```

`Data` gains `StitchPart` and `StitchPartTrial`, `TrialIndex` is renumbered `1..N`, and `Info.Stitch.Parts` lists the source sessions. The result is an ordinary session file. The Copy tab ([Stitching ePsych files](Copy-Tab#stitching-epsych-files)) writes it as `<earliest file name>_stitched.mat` in the session folder, in place of the individual files, so the folder holds one behavior file and a scan associates it. Association, pairing and the behavior file treat it like any other. Overlapping sessions, different subjects and already-stitched files are refused.

## Digital lines and polarity

```matlab
E = ds.digitalEvents();      % E.events (one field per line), E.Fs, E.nSamples, E.digInNames, E.digInNativeNames
```

Events are the **high runs** of each line, as `[k x 2]` onset/offset seconds with `t = row / Fs`. Reading them can mean reading the recording, so they are cached in `<output folder>/<Name>_events.mat`; `Refresh=true` re-reads, `Cache=false` skips the cache. The cache holds the lines under their native names and is keyed by the reader, the files, their modification times and the sample count.

**Line names.** The lines are named after loading: a `LineNames` entry (`"native=name"`) when there is one, else the custom name (`LabelField = "custom"`) or the native one (`"native"`). Both come from `ds.TrialConfig` (the config's `Signals.LabelField` / `Signals.LineNames`) or can be passed:

```matlab
E = ds.digitalEvents(LineNames=["TTL3=Stim" "TTL4=InTrial"]);   % Open Ephys lines are TTL1..TTLn
E = ds.digitalEvents(LineNames="PC3_=InTrial");                 % TDT lines are the epoc stores
E = ds.digitalEvents(Relabel=false);                            % keyed by the native names
```

Renaming a line never re-reads the recording. `TrialLine` and `InvertedLines` refer to the final names.

**Prefetching.** Reading the lines of many recordings is slow the first time. Calling `digitalEvents` once per dataset fills the caches, so later pairing, the behavior step and the Trials tab take them from disk; this is what the Trials tab's **Prefetch ticked** button does for every ticked dataset with a trial source:

```matlab
for d = P.Datasets
    if d.behaviorSource() ~= ""; d.digitalEvents(); end   % an Epsych2 session, or TDT epocs
end
```

Lines whose TTL logic is inverted (on while low) are named in `Signals.InvertedLines` / `ds.TrialConfig.InvertedLines`:

```matlab
[ev, applied] = digitalLinePolarity(E.events, "Stim", E.nSamples, E.Fs);
```

An inverted line's intervals are the complement of its high runs inside the recording, so a low stretch at either end counts as an interval. Polarity applies everywhere events are produced: the Signals step's files (and therefore the exports), `ChronuxDataset` with `Signal="RAW"`, `intan2matlab`, and the pairing below.

## Pairing trials with the trial line

Epsych2 holds a line high for the duration of each trial (`InTrial` by default). `pairEpsychTrials` pairs them **in order**: trial 1 with the first interval, and so on. The Epsych2 timestamps do not decide the pairing; they only check it (the timing check, below).

```matlab
P = pairEpsychTrials(trials, E.events, E.Fs, TrialLine="InTrial", NumSamples=E.nSamples, Warn=false);
P.nPaired, P.countMismatch, P.timingMismatch, P.partialIntervals, P.unpairedTrials
```

| Option | Meaning |
| --- | --- |
| `TrialLine` | the digital line marking trials (default `"InTrial"`) |
| `InvertedLines` | lines to treat as active low before pairing (pass none if the events already had polarity applied) |
| `NumSamples` | the recording's sample count, used to flag intervals that touch its start or end |
| `CutTrials`, `CutIntervals` | `[fromStart fromEnd]` counts dropped before pairing |
| `DropIntervals` | indices of single trial-line intervals to drop from the middle of the list (a glitch pulse), numbered as in `P.intervals` |
| `SignalFs` | struct of derived-signal rates, to add sample columns at those rates |
| `Warn` | `false` silences the count-mismatch and timing-mismatch warnings |

The result has one row per trial: `interval`, `onset` / `offset` (s), `onsetSample` / `offsetSample` (1-based at the recording rate), `signalSamples.<SIG>`, and `flag` (`ok`, `partial`, `cut`, `unpaired`). It also carries `intervals`, `events` (polarity applied), `partialIntervals`, `unpairedTrials`, `unpairedIntervals`, `lines.<line>` (the other lines' intervals within each trial), `countMismatch`, `timingMismatch`, `timingChecked`, `warnings` and `columns`.

**When the counts differ**, the first `min(nTrials, nIntervals)` still pair and the result carries a warning. Resolve it by cutting from either end, or by dropping a single interval from the middle. A recording started late loses its first trials; one stopped early loses its last; a spurious pulse adds an interval. See [Trials tab](Trials-Tab#how-trials-are-paired).

**Timing check.** Pairing by order cannot tell a good pairing from one thrown off by a glitch pulse plus a missing pulse: the counts still agree, and every trial after the glitch gets the wrong interval. When the session has Epsych2's `computerTimestamp`, each paired trial is checked against it. Epsych2 logs that time after the trial line goes off and starts the next trial only after that, so on the recording's clock a trial's timestamp must fall after its own interval ends and before the next trial's interval begins (within 0.5 s, `timingTolerance`, for the drift between the two clocks). The two clocks differ by one offset for the whole session, so the first trial that no offset fits together with the trials before it is `timingMismatch` (its row; 0 when none), with a `pairEpsychTrials:TimingMismatch` warning when the counts agree. `timingChecked` counts the trials checked; a session without `computerTimestamp` is not checked (0).

## On a dataset

```matlab
P = ds.pairTrials();                      % reads the session and the cached events; reuses recorded cuts
P = ds.pairTrials(Cuts="none");           % ignore the recorded cuts
P = ds.pairTrials(Cuts=struct('trials', [3 0], 'intervals', [1 0]));   % try these cuts
P = ds.pairTrials(Cuts=struct('trials', [0 0], 'intervals', [0 0], 'drop', 17));   % ... or drop interval 17 (a glitch pulse)
P.status, P.recorded, P.stale
```

Settings come from `ds.TrialConfig`: the trial line, inverted lines, the label field, the line names and the rates of the enabled derived signals. `EphysPipeline` fills it from the config (`EphysPipelineConfig.trialConfig(cfg)`).

A pairing is **reviewed, not trusted**. Record your decision:

```matlab
[file, saved] = ds.setTrialPairing(P, "approved");   % saves the cuts + a fingerprint in the manifest
ds.setTrialPairing(P, "unreviewed");
ds.setTrialPairing([]);                              % clear the record
```

`saved` says whether the manifest was written (`writeManifest` warns why when it was not; the record then holds only in this dataset object). The manifest holds this call's record even when another session (the app) saved a different pairing since this object last read the manifest; that session's other edits stay. An existing `<Name>_behavior.mat` that does not already carry this record is rewritten with `P`, so the status the analysis and the epoch export read from it follows every approval; `file` names it (`""` when there was none to rewrite). No behavior file is created here.

Later calls reuse the recorded cuts and drops while the fingerprint still matches (the session file, its trial count, start time and first timestamp, the trial line, its polarity and the line's intervals). When something changed, the cuts are dropped and the result comes back with `stale = true`.

**Automatic approval.** The easy case need not wait for a review:

```matlab
[P, tf] = ds.autoApproveTrialPairing(P);   % tf: whether it approved
P.status, P.autoApproved
```

It approves and records `P`, marked automatic (`auto_approved` in the manifest, `autoApproved` in the result), only when it is not approved yet, cuts and drops nothing, the session has as many trials as the trial line has intervals (at least one), the Epsych2 timestamps agree with the line (`timingMismatch` is 0) and no trial is paired with an interval cut off by the recording's start or end (no `partial` flag). A count mismatch, a timing mismatch, a partial edge interval and any pairing that needed cuts or drops are left for review. With `Behavior.AutoApprove` in the config, the behavior step and the Trials tab call it for you; the result row then reads `auto-approved`.

## Derived events

A derived event is a new digital line made from an existing one: the intervals of a line in the trials that meet conditions on the trial parameters. With a `Depth` parameter of `0 -2 -4 ... -16`, `Depth >= -6` makes one group of trials and `Depth < -6 & Depth >= -10` another; each becomes a line of its own name. Everything downstream takes it like a recorded line: the behavior file, the dataset browser and the analysis app (an event reference can name it), the Visualize tab, and the NWB export, which describes each by its definition. The definitions are `Behavior.DerivedEvents` in the config, edited in the **Derived events...** window of the [Trials tab](Trials-Tab#derived-events), and each is a struct:

| Field | Default | Meaning |
| --- | --- | --- |
| `Name` | `""` | the new line's name: a valid MATLAB identifier that is no line yet (not `Trial`, the trial line, a recorded line or an earlier derived event) |
| `Line` | `"Trial"` | the line whose intervals are taken; `"Trial"` is the trial line, and an earlier derived event counts too |
| `Conditions` | none | one or more logical expressions over the trial columns, in the trial-filter language of the analysis (`"Depth >= -6"`, `"Hit \| FA"`, `ismember(Level, [40 60])`); never passed to `eval` |
| `Combine` | `"all"` | `"all"`: a trial must meet every condition; `"any"`: at least one |
| `InDataset` | `false` | also put the line in the extract's `events` and a true / false trials column of its name in the behavior file |

An interval of `Line` belongs to the paired trial whose `[TrialOnset, TrialOffset]` holds its onset, and is kept when that trial meets the conditions; intervals outside every paired trial are dropped. The definitions are made in order, so one can build on an earlier one, and they need a pairing (`Behavior.PairTrials`).

```matlab
cfg = EphysPipelineConfig();
cfg.Behavior.DerivedEvents = [ ...
    struct('Name', "Shallow", 'Line', "Trial", 'Conditions', "Depth >= -6", 'Combine', "all", 'InDataset', false), ...
    struct('Name', "Mid", 'Line', "Stim", 'Conditions', ["Depth < -6" "Depth >= -10"], 'Combine', "all", 'InDataset', true)];
ds.TrialConfig = EphysPipelineConfig.trialConfig(cfg);

P = ds.pairTrials(Warn=false);
out = ds.behaviorToMat(Pairing=P, Overwrite=true);    % makes them from the pairing, keeps them in the file
out.derivedEvents, out.derivedFailed                  % the names made; one message per definition left out

D = ds.readDerivedEvents();                           % 1 x 2 struct array, from <Name>_behavior.mat
D(2).description                                      % "Stim intervals of the trials where (Depth < -6) & (Depth >= -10)"
D(2).intervals                                        % [k x 2] seconds, t = row/Fs like the recorded lines
```

`deriveEvents` does the same on any events struct and trials table, without a dataset:

```matlab
[trials, ~, ~] = ds.readBehavior();
[ev, D, failed] = deriveEvents(P.events, [trials, P.columns], cfg.Behavior.DerivedEvents, ...
    TrialLine=P.trialLine, OnError="skip");
ev.Shallow                                            % the new line's intervals, added to the events struct
D(1).trials                                           % [nTrials x 1] logical: which trials met the conditions
```

The behavior file then holds `behavior.derivedEvents` (each definition with its `intervals`, `trials` mask, `expression`, `description` and counts), and each line is in every trial's `TrialEvents` / `TrialEventSamples` next to the recorded lines. With `InDataset`, the trials table has the logical column, and `behaviorToMat` brings an existing extract's `events` up to date without deriving the signals again (`UpdateExtract=true`, the default; `out.extractFiles` lists the files).

One config serves many sessions, so a definition a session cannot meet (a condition on a parameter its trials lack) is left out of that session with a warning (`EphysDataset:behaviorStruct:DerivedEvent`) and listed in `behavior.derivedEventsFailed`; the others are still made. Without a pairing none are made.

## TDT epocs as trials

A TDT block ([TDT Synapse blocks](Custom-Recording-Formats#tdt-synapse-blocks)) has no Epsych2 session of its own, but its epoc stores can give the trials. When no session is associated and the trial line, by its final name, is one of the block's epoc stores, each epoc of that store is one trial (`ds.behaviorSource()` returns `"epocs"` and the store; an associated Epsych2 session always wins):

```matlab
cfg = EphysPipelineConfig();
cfg.Signals.LineNames = "PC3_=InTrial";            % the store that marks the trials, named as the trial line
ds = EphysDataset("D:\TDT\Tank\SUBJ01-260908-103949");   % a block folder
ds.TrialConfig = EphysPipelineConfig.trialConfig(cfg);
[src, store] = ds.behaviorSource()                 % "epocs", "PC3_"
[trials, info, meta] = ds.readBehavior();          % TrialIndex, the store's values, one column per other store
P = ds.pairTrials();                               % one to one with the store's own line: "approved"
ds.behaviorToMat(Pairing=P);
```

Every other epoc store except `Tick` becomes a parameter column: the value it holds at the trial's onset (`NaN` when none is active). There are no response codes, so a response selection in the analysis raises `selectTrials:NoRespCode`. The pairing matches one to one, so a new result is approved automatically (`autoApproved`). The behavior step pairs and writes these trials as it does a session's (its association row still reports the Epsych2 outcome, `no session` or `unmatched`), and the Trials tab loads them too. Details: [EphysPipeline: Epsych2 sessions](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#epsych2-sessions).

## Writing the behavior file

```matlab
out = ds.behaviorToMat(Pairing=P);        % <output folder>/<Name>_behavior.mat
out.nTrials, out.paired                   % paired: the pairing columns were written
out.derivedEvents                         % the derived events made from the pairing
```

The file holds the variable `behavior`, with the trials table (plus the pairing columns), the Epsych2 `Info`, metadata, a `pairing` summary and the `derivedEvents`, and the variable `conversion`, the file's provenance with the dataset's tags and [variables](Working-with-Datasets#dataset-variables) as they were when it was written. It is the only output that carries behavior data. `Overwrite=true` replaces an existing file, `File=` writes elsewhere, and `ds.behaviorStruct(Pairing=P)` gives the same struct without writing. Field by field: [Output files](Output-Files#behavior).

Writing it is also what the manifest's `processing.behavior` record notes: the options, the pairing taken, the trial settings with the derived events' definitions, and the extract files brought up to date. Read the file back with `ds.outputs().Behavior`, or in the [dataset browser](Dataset-Browser-Scripting) and the analysis, which take the trials, the pairing status and the derived events from it.

## A complete script

```matlab
P = EphysProject("D:\EPHYS\SUBJ-ID-1255");  P.refresh();
T = findEpsychSessions("D:\EPHYS\SUBJ-ID-1255");

for d = P.Datasets
    if d.BehaviorFile == ""
        m = matchEpsychSession(T, d);
        if m.file == "" || m.ambiguous
            fprintf("%s: %s\n", d.Name, m.reason);  continue
        end
        d.BehaviorFile = m.file;  d.writeManifest();
    end
    pr = d.pairTrials(Warn=false);
    pr = d.autoApproveTrialPairing(pr);     % approves matching counts without cuts, when the timing agrees
    if ~pr.recorded; d.setTrialPairing(pr, pr.status); end   % record the rest as unreviewed
    if pr.status ~= "approved"
        fprintf("%s: %d trials vs %d intervals - review on the Trials tab\n", ...
            d.Name, pr.nTrials, pr.nIntervals);
        continue
    end
    d.behaviorToMat(Pairing=pr, Overwrite=true);
end
```

In a pipeline run the `behavior` step does all of this, reusing recorded pairings, approving matching ones when `Behavior.AutoApprove` is on, recording the others as unreviewed, and reporting mismatches as `count mismatch` result rows ([Running pipelines from scripts](Running-Pipelines-from-Scripts)). Unlike the loop above, it writes the behavior file of an unapproved pairing too: an unreviewed pairing never blocks the outputs, the review is yours to do. The **standalone** generated script's behavior block does the same as the step: it matches, pairs, auto-approves when the config says so, and writes the behavior file.

## Related

- [Trials tab](Trials-Tab) — reviewing and approving pairings.
- [Loading outputs](Loading-Outputs#trial-aligned-analysis) — using the trial columns.
- [Dataset browser scripting](Dataset-Browser-Scripting) — the data cut into one epoch per paired trial, across datasets.
- [Analysis toolbox exports](Analysis-Toolbox-Exports) — handing those epochs to Chronux, FieldTrip and the other toolboxes.
- [API: Functions](API-Functions) — every Epsych2 helper's options.
