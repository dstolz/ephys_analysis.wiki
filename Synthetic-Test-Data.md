The repository can generate a complete, realistic project: recordings with spiking units and artifacts, Epsych2 sessions, ground-truth sorted output, a probe map and a ready config. Use it to learn the app, to try a change, or as fixtures in your own tests. No real data and no Python are needed. To shape the data yourself (which units respond to which events, event-locked LFP, the timing of a real session), use the [Synthetic tab](Synthetic-Tab) or the functions behind it ([below](#designing-the-data)).

```matlab
S = makeSyntheticProject("D:\scratch\synthetic_ephys");            % about 250 MB
S = makeSyntheticProject("D:\scratch\synth_small", Preset="small"); % about 40 MB
```

In the app: **File → Create synthetic test project...**, which asks for a parent folder (the project goes into its `synthetic_ephys` subfolder), a size and the recording format (Intan RHX, or an Open Ephys session in the Binary, Open Ephys or NWB format), writes the project, opens its config and scans it ([Synthetic test project](Synthetic-Tab#synthetic-test-project), [Quick start](Quick-Start)). From a script, `makeSyntheticProject(root, Format="openephys-binary")` does the same for Open Ephys, and `app.createSyntheticProject(root)` does it in a running app. The menu offers Intan RHX (`"traditional"`) and the Open Ephys formats; `"one-file-per-signal"`, `"binary"` and `"tdt"` (TDT Synapse blocks) come from the function only.

[`S_ExampleAnalysis.m`](https://github.com/dstolz/ephys_analysis/blob/main/S_ExampleAnalysis.m), in the repository root, is a walkthrough that runs on any machine: it writes a small synthetic project to `tempdir` and goes through the project, the pairing review, the pipeline, the outputs, unit quality, a PSTH, response statistics and a population summary.

## What a project contains

```text
<root>/
├─ synthetic_pipeline.json          a config with behavior, artifacts, signals, spikes and export on
├─ SYNTH-01_probe.json              a probe map matching the channel count
├─ README.txt                       what is here and what each dataset should show
└─ SYNTH-01/
   └─ SYNTH-01_<yymmdd>_<HHMMSS>/   one recording per scenario, on consecutive days
      ├─ *.rhd                      Intan RHX-style files
      ├─ SYNTH-01_<yymmdd>T<HHMMSS>.mat    its Epsych2 session
      ├─ SYNTH-01_..._manifest.json        probe and session already associated
      ├─ SYNTH-01_..._synthetic.json       the seed, the schedule's source and the design
      └─ kilosort4/                        ground-truth units as Kilosort4 / phy output (params.py, spike_*.npy, ...)
```

With an Open Ephys `Format`, each recording is an Open Ephys GUI session instead: the folder is named as the GUI names it (`SYNTH-01_<yyyy-MM-dd>_<HH-mm-ss>`) and holds `Record Node 101/` in the chosen record engine, with channels `CH1`… and lines `TTL1`…`TTL6`. The config then sets `Project.NamePattern` to `OpenEphysReader.DefaultNamePattern` and names the lines with `Signals.LineNames` (`TTL1=Trough`, `TTL2=Platform`, `TTL3=Stim`, `TTL4=InTrial`, …).

With `Format="tdt"`, each recording is a TDT Synapse block (`SYNTH-01-<yyMMdd>-<HHmmss>`: `.tsq` + `.tev`) with stream `Wav1` of `Ch1`… in float32 volts, at a TDT rate (24414.0625 Hz, or 12207.03125 Hz for the small preset), no accelerometer inputs, and the lines as strobe epoc stores `PC0_`…`PC5_`. The config sets `Project.NamePattern` to `TDTReader.DefaultNamePattern` and names the stores (`PC0_=Trough`, …, `PC3_=InTrial`, …).

Each recording holds:

- LFP rhythms with a depth profile, 1/f-like and white noise, 60 Hz line noise and a stimulus-evoked potential;
- spiking units with realistic waveforms spread over neighbouring sites;
- two artifacts, one saturating the ADC;
- the lab's six digital lines: `Trough`, `Platform`, `Stim`, `InTrial` (the trial line), `RespWindow`, `Commutator`;
- three accelerometer inputs at a quarter of the amplifier rate (Intan and Open Ephys formats; not `"binary"` or `"tdt"`);
- an Epsych2 session with one trial per `InTrial` interval, starting 65 s before the recording as in the lab;
- with `SortedOutput` (on by default), the ground-truth units as Kilosort4 / phy files in `kilosort4/`, where a sorting run would put them, plus a noise cluster.

Presets: **standard** (30 kHz, 16 channels, 12 trials, 30 s files) and **small** (20 kHz, 8 channels, 6 trials, 10 s files). `Fs`, `NumChannels`, `NumTrials` and `FileSeconds` override the preset.

## The four scenarios

The recordings differ in how they cover their session, so the [Trials tab](Trials-Tab) has one case of each kind to review:

| Scenario | What happened | Cuts that resolve it |
| --- | --- | --- |
| `clean` | the recording covers every trial | none |
| `late-start` | the recording started during trial 3 | 3 trials and 1 interval from the start |
| `early-stop` | the recording stopped during trial N−2 | 3 trials and 1 interval from the end |
| `spurious` | a 40 ms `InTrial` pulse before the first trial | 1 interval from the start |

`S.datasets(k).expectedCuts` holds the cuts for each one, which is what makes these useful as test fixtures.

## Options

`makeSyntheticProject(root, Name=Value)`:

| Option | Default | Meaning |
| --- | --- | --- |
| `Preset` | `"standard"` | `"standard"` or `"small"` |
| `Subject` | `"SYNTH-01"` | subject name used in folder and file names |
| `Scenarios` | all four | any subset, in any order |
| `Format` | `"traditional"` | `"traditional"`, `"one-file-per-signal"`, `"binary"`, `"openephys-binary"`, `"openephys-legacy"`, `"openephys-nwb"` or `"tdt"` |
| `Parts` | `1` | Open Ephys formats only: recordings per session (recording stopped and restarted, 2 s apart, each boundary between trials) |
| `Fs`, `NumChannels`, `NumTrials`, `FileSeconds` | from the preset | override it (`"tdt"`: `Fs` must divide TDT's 195312.5 Hz clock) |
| `Seed` | `1` | dataset *k* uses `Seed + k − 1` |
| `SortedOutput` | `true` | write the ground-truth units as Kilosort4 / phy output |
| `Artifacts` | `true` | write the two artifacts |
| `InvertedLines` | none | lines written active low (and listed in the config's `Signals.InvertedLines`) |
| `Overwrite` | `false` | replace a project **this function wrote**; it never deletes anything else |
| `ProgressFcn` | none | `fcn(fraction, message)` |

The result `S` has `root`, `subject`, `preset`, `format`, `configFile`, `probeFile`, `readmeFile`, `datasets` (the truth of each recording), `bytes` and `options`.

Writing into a folder that is not empty raises `makeSyntheticProject:Exists`; `Overwrite=true` on a folder this tool did not write raises `makeSyntheticProject:NotSynthetic`.

## One recording

```matlab
T = makeSyntheticRecording("D:\scratch\rec1", Scenario="late-start", Fs=20000, NumChannels=8, ...
                           NumTrials=6, FileSeconds=10, Seed=3);
T.nSamples, T.duration, T.digInNames
T.units(1).samples          % the injected spike samples (ground truth)
T.artifacts                 % [k x 2] seconds
T.trials                    % the trial onsets and offsets that were written
T.expectedCuts              % cuts that make the pairing come out clean
```

`Format="one-file-per-signal"`, `Format="binary"`, the three Open Ephys formats and `Format="tdt"` write the same data in the other layouts, which is how the readers are tested against each other. For Open Ephys, `Parts=k` splits the session into *k* recordings, and `T.events` is then what an Open Ephys reader sees: intervals split at the boundaries, and a line already high when a recording starts is lost where the format cannot know it. The Open Ephys sample count is a multiple of 1024, the TDT one of 256. `T.lineNames` holds the `Signals.LineNames` entries for those formats (`TTL4=InTrial`, `PC3_=InTrial`). `makeSyntheticProbe(nChan, ...)` builds a matching probe map (multi-shank linear, sites staggered in x).

Other options: `Design` (a `SyntheticDesign`, below), `Session` (a schedule from `syntheticSessionSchedule`, below), `MaxDuration` (with a session: stop the recording early), `AcqTime`, `Probe` / `ProbeFile` / `WriteProbe`, `WriteManifest` and `PreviewOnly` (write nothing; return at once what would be written, with the model). `T.designFile` is the `<Name>_synthetic.json` written next to the data.

## Designing the data

The generator separates **what** the recording holds from **when** the events happen:

| Piece | What it is |
| --- | --- |
| [`SyntheticDesign`](API-SyntheticDesign) | the neural signals: a table of units (baseline rate; a line and edge to respond to, with latency, duration, gain, shape, jitter, and an Epsych2 parameter that scales the response), a table of event-locked LFP components (oscillations, phase-locked or not, and evoked potentials, spread over the probe's depth by a profile) and the background (rhythms, 1/f-like and white noise, line noise). `SyntheticDesign.builtIn(nChannels)` is what the generator writes by default; `save` / `load` keep a design as JSON |
| `syntheticTaskSchedule` | the built-in AM-detection task: the six lines and the trials of one session, drawn from the random stream, with a `Scenario` |
| `syntheticSessionSchedule` | the schedule of a real Epsych2 session: a dataset's own recorded lines and its reviewed pairing (`Timing="recording"`), or lines rebuilt from the session's parameters (`Timing="session"`). The synthetic recording gets a copy of the session; the source is only read |
| `syntheticModel` | resolves a design against a schedule: spike trains, LFP components and artifacts. `makeSyntheticRecording` writes it, and `PreviewOnly=true` returns it without writing, which is what the Synthetic tab previews |

```matlab
S = syntheticSessionSchedule(ds);                        % ds: an EphysDataset with a BehaviorFile
D = SyntheticDesign();
u = SyntheticDesign.newUnit("tone", "Stim");             % phasic-tonic, gain 4, 15 ms latency
u.Parameter = "Depth";                                   % the response grows with the AM depth
D.Units = u;
D.LFP = SyntheticDesign.newLFP("oscillation", "Stim");   % 40 Hz, phase-locked
T = makeSyntheticRecording("D:\scratch\SYN-01_260101_120000", Subject="SYN-01", Session=S, Design=D);
```

The same seed and settings give the same data in every format. The [Synthetic tab](Synthetic-Tab) edits a design in tables, previews it (rasters, PSTHs, the LFP and the probe) and writes one dataset.

## Scoring detection

`benchmarkDetection` writes synthetic recordings whose truth is known (each unit's spike rows and template, each artifact period), runs spike detection over the whole recording and the automatic artifact detector, and scores them: per-unit recall with its SNR, per-channel precision, duplicate and noise-crossing rates, and artifact recall, coverage, edge errors and false intervals.

```matlab
R = benchmarkDetection(Seeds=1:3);                                       % default design and settings
R = benchmarkDetection(DetectOptions=struct('ThresholdScope', "recording"));
disp(R.units); disp(R.summary)
```

`ReportFile=` writes the result as JSON, with the code version. The suite `test_DetectionBenchmark` (tag `Benchmark`) holds the default settings to regression floors ([Testing](Testing)).

## Running the generated project

```matlab
S    = makeSyntheticProject("D:\scratch\synthetic_ephys", Preset="small");
cfg  = EphysPipelineConfig.load(S.configFile);
pipe = EphysPipeline(cfg);
disp(pipe.plan());
R = pipe.run();

out = pipe.outputsFor(pipe.Project.Datasets(1));
disp(out.inventory());
```

The config enables behavior (matching and pairing), artifacts, signals (LFP, MUA, and AUX for the formats that have it), spikes (threshold detection, with waveforms) and export (Chronux and FieldTrip, with units, detected spikes and events), with outputs next to each recording. Sorting is off, because it needs Python — but the ground-truth sorted output is already in each `kilosort4/`, so the export's units, the [Review tab](Review-Tab) and the analysis module have sorted units to read.

## Using it in tests

The truth structs make assertions straightforward:

```matlab
S  = makeSyntheticProject(tempname, Preset="small", Scenarios=["clean" "late-start"]);
P  = EphysProject(S.root);  P.refresh();
d  = P.dataset(S.datasets(1).name);
E  = d.digitalEvents(Cache=false);
assert(isequal(round(E.events.InTrial * d.Fs), round(S.datasets(1).events.InTrial * d.Fs)));

pr = d.pairTrials(Warn=false);
assert(~pr.countMismatch);

d2 = P.dataset(S.datasets(2).name);
c  = S.datasets(2).expectedCuts;
pr2 = d2.pairTrials(Cuts=c, Warn=false);
assert(~pr2.countMismatch);
```

The repository's own suites do exactly this; see [Testing](Testing).
