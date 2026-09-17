Behavior comes from [Epsych2](https://github.com/dstolz/epsych2), which saves one `.mat` per session. The pipeline associates a session with its recording, pairs each trial with an interval of a digital line, and writes both into `<Name>_behavior.mat`. This page covers that from a script. The interactive side is the [Trials tab](Trials-Tab).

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

`match` carries `file`, `method`, `candidates`, `ambiguous` and `reason`. In a pipeline run, the `behavior` step does this for every selected dataset ([Project tab](Project-Tab#behavior-epsych2-sessions)).

## Digital lines and polarity

```matlab
E = ds.digitalEvents();      % E.events (one field per line), E.Fs, E.nSamples, E.digInNames
```

Events are the **high runs** of each line, as `[k x 2]` onset/offset seconds with `t = row / Fs`. Reading them can mean reading the recording, so they are cached in `<output folder>/<Name>_events.mat`; `Refresh=true` re-reads, `Cache=false` skips the cache.

Lines whose TTL logic is inverted (on while low) are named in `Signals.InvertedLines` / `ds.TrialConfig.InvertedLines`:

```matlab
[ev, applied] = digitalLinePolarity(E.events, "Stim", E.nSamples, E.Fs);
```

An inverted line's intervals are the complement of its high runs inside the recording, so a low stretch at either end counts as an interval. Polarity applies everywhere events are produced: the Signals step's files (and therefore the exports), `ChronuxDataset` with `Signal="RAW"`, `intan2matlab`, and the pairing below.

## Pairing trials with the trial line

Epsych2 holds a line high for the duration of each trial (`InTrial` by default). `pairEpsychTrials` pairs them **in order**: trial 1 with the first interval, and so on. The Epsych2 timestamps are never used.

```matlab
P = pairEpsychTrials(trials, E.events, E.Fs, TrialLine="InTrial", NumSamples=E.nSamples, Warn=false);
P.nPaired, P.countMismatch, P.partialIntervals, P.unpairedTrials
```

| Option | Meaning |
| --- | --- |
| `TrialLine` | the digital line marking trials (default `"InTrial"`) |
| `InvertedLines` | lines to treat as active low before pairing (pass none if the events already had polarity applied) |
| `NumSamples` | the recording's sample count, used to flag intervals that touch its start or end |
| `CutTrials`, `CutIntervals` | `[fromStart fromEnd]` counts dropped before pairing |
| `SignalFs` | struct of derived-signal rates, to add sample columns at those rates |
| `Warn` | `false` silences the count-mismatch warning |

The result has one row per trial: `interval`, `onset` / `offset` (s), `onsetSample` / `offsetSample` (1-based at the recording rate), `signalSamples.<SIG>`, and `flag` (`ok`, `partial`, `cut`, `unpaired`). It also carries `intervals`, `events` (polarity applied), `partialIntervals`, `unpairedTrials`, `unpairedIntervals`, `lines.<line>` (the other lines' intervals within each trial), `countMismatch`, `warnings` and `columns`.

**When the counts differ**, the first `min(nTrials, nIntervals)` still pair and the result carries a warning. Resolve it by cutting from either end. A recording started late loses its first trials; one stopped early loses its last; a spurious pulse adds an interval. See [Trials tab](Trials-Tab#how-trials-are-paired).

## On a dataset

```matlab
P = ds.pairTrials();                      % reads the session and the cached events; reuses recorded cuts
P = ds.pairTrials(Cuts="none");           % ignore the recorded cuts
P = ds.pairTrials(Cuts=struct('trials', [3 0], 'intervals', [1 0]));   % try these cuts
P.status, P.recorded, P.stale
```

Settings come from `ds.TrialConfig`: the trial line, inverted lines, the label field and the rates of the enabled derived signals. `EphysPipeline` fills it from the config (`EphysPipelineConfig.trialConfig(cfg)`).

A pairing is **reviewed, not trusted**. Record your decision:

```matlab
ds.setTrialPairing(P, "approved");     % saves the cuts + a fingerprint in the manifest
ds.setTrialPairing(P, "unreviewed");
ds.setTrialPairing([]);                % clear the record
```

Later calls reuse the recorded cuts while the fingerprint still matches (the session, trial count, trial line, its polarity and the line's intervals). When something changed, the cuts are dropped and the result comes back with `stale = true`.

## Writing the behavior file

```matlab
out = ds.behaviorToMat(Pairing=P);        % <output folder>/<Name>_behavior.mat
out.nTrials, out.paired
```

The file holds one variable, `behavior`, with the trials table (plus the pairing columns), the Epsych2 `Info`, metadata and a `pairing` summary. It is the only output that carries behavior data. Field by field: [Output files](Output-Files#behavior).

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
    if pr.countMismatch
        fprintf("%s: %d trials vs %d intervals - review on the Trials tab\n", ...
            d.Name, pr.nTrials, pr.nIntervals);
        continue
    end
    d.setTrialPairing(pr, "approved");
    d.behaviorToMat(Pairing=pr, Overwrite=true);
end
```

In a pipeline run the `behavior` step does all of this, reusing recorded pairings and reporting mismatches as `count mismatch` result rows ([Running pipelines from scripts](Running-Pipelines-from-Scripts)).

> The **standalone** generated script loads and saves the session but does not pair trials. Use a pipeline run, or `pairTrials` as above, when you need the pairing columns.

## Related

- [Trials tab](Trials-Tab) — reviewing and approving pairings.
- [Loading outputs](Loading-Outputs#trial-aligned-analysis) — using the trial columns.
- [API: Functions](API-Functions) — every Epsych2 helper's options.
