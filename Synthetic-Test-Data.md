The repository can generate a complete project of deliberately simple, exactly known data: recordings with spiking units and artifacts, Epsych2 sessions, ground-truth sorted output, a probe map and a ready config. Because every signal is a shape you can state in a sentence, the right answer is known, and you can check whether the pipeline and the time-locked analyses recover it. Use it to learn the app, to try a change, or as fixtures in your own scripts and tests. No real data and no Python are needed. To shape the data yourself (which units respond to which events, and when), use the [Synthetic tab](Synthetic-Tab) or the functions behind it ([below](#designing-the-data)).

```matlab
S = makeSyntheticProject("D:\scratch\synthetic_ephys");            % about 250 MB
S = makeSyntheticProject("D:\scratch\synth_small", Preset="small"); % about 40 MB
```

In the app: **File → Create synthetic test project...**, which asks for a parent folder (the project goes into its `synthetic_ephys` subfolder), a size and the recording format (Intan RHX, or an Open Ephys session in the Binary, Open Ephys or NWB format), writes the project, opens its config and scans it ([Synthetic test project](Synthetic-Tab#synthetic-test-project), [Quick start](Quick-Start)). From a script, `makeSyntheticProject(root, Format="openephys-binary")` does the same for Open Ephys, and `app.createSyntheticProject(root)` does it in a running app. The menu offers Intan RHX (`"traditional"`) and the Open Ephys formats; `"one-file-per-signal"`, `"binary"` and `"tdt"` (TDT Synapse blocks) come from the function only.

[`S_ExampleAnalysis.m`](https://github.com/dstolz/ephys_analysis/blob/main/analysis/scripts/S_ExampleAnalysis.m), in `analysis/scripts`, is a walkthrough that runs on any machine: it writes a small synthetic project to `tempdir` and goes through the project, the pairing review, the pipeline, the outputs, unit quality, a PSTH, response statistics and a population summary.

<!-- toc -->
**Contents**

- [What a project contains](#what-a-project-contains)
- [The four scenarios](#the-four-scenarios)
- [Options](#options)
- [One recording](#one-recording)
- [Designing the data](#designing-the-data)
- [Scoring detection](#scoring-detection)
- [Running the generated project](#running-the-generated-project)
- [Using it in your own checks](#using-it-in-your-own-checks)

<!-- /toc -->

## What a project contains

```text
<root>/
├─ synthetic_pipeline.json          a config with behavior, artifacts, signals and spikes on
├─ SYNTH-01_probe.json              a probe map matching the channel count
├─ README.txt                       what is here and what each dataset should show
└─ SYNTH-01/
   └─ SYNTH-01_<yymmdd>_<HHMMSS>/   one recording per scenario, on consecutive days
      ├─ *.rhd                      Intan RHX-style files
      ├─ SYNTH-01_<yymmdd>T<HHMMSS>.mat    its Epsych2 session
      ├─ SYNTH-01_..._manifest.json        probe and session already associated
      ├─ SYNTH-01_..._synthetic.json       the seed, the scenario and the design
      └─ kilosort4/                        ground-truth units as Kilosort4 / phy output (params.py, spike_*.npy, ...)
```

With an Open Ephys `Format`, each recording is an Open Ephys GUI session instead: the folder is named as the GUI names it (`SYNTH-01_<yyyy-MM-dd>_<HH-mm-ss>`) and holds `Record Node 101/` in the chosen record engine, with channels `CH1`… and lines `TTL1`…`TTL6`. The config then sets `Project.NamePattern` to `OpenEphysReader.DefaultNamePattern` and names the lines with `Signals.LineNames` (`TTL1=Trough`, `TTL2=Platform`, `TTL3=Stim`, `TTL4=InTrial`, …).

With `Format="tdt"`, each recording is a TDT Synapse block (`SYNTH-01-<yyMMdd>-<HHmmss>`: `.tsq` + `.tev`) with stream `Wav1` of `Ch1`… in float32 volts, at a TDT rate (24414.0625 Hz, or 12207.03125 Hz for the small preset), no accelerometer inputs, and the lines as strobe epoc stores `PC0_`…`PC5_`. The config sets `Project.NamePattern` to `TDTReader.DefaultNamePattern` and names the stores (`PC0_=Trough`, …, `PC3_=InTrial`, …).

The signals are simple on purpose (the built-in design, `SyntheticDesign.builtIn`). Each recording holds:

- white Gaussian noise (10 µV RMS) and a 2 Hz sine (100 µV) on every channel; the sine stands in for the ongoing LFP, so that the artifact detector, whose threshold follows each channel's running RMS, behaves as on a real recording instead of flagging every spike and evoked potential;
- spiking units, `max(2, round(NumChannels/2))` of them, each a fixed waveform (a negative Gaussian trough, sigma 0.2 ms) on one channel only, every spike the same size, with amplitudes from 200 down to 60 µV and Poisson firing (2 ms dead time) at 5 Hz. Every second unit is driven: its rate is five times higher from 20 to 220 ms after each `Stim` onset. The third unit is silenced from 0 to 500 ms after it. The rest do not respond;
- an evoked potential: a −150 µV raised-cosine deflection on every channel from 20 to 70 ms after each `Stim` onset, peaking at 45 ms;
- two artifacts, a 150 ms noise burst and a 400 ms step that saturates the ADC;
- the lab's six digital lines: `Trough`, `Platform`, `Stim`, `InTrial` (the trial line), `RespWindow`, `Commutator`;
- three accelerometer inputs at a quarter of the amplifier rate (Intan and Open Ephys formats, the full rate in the one-file-per-signal layout; not `"binary"` or `"tdt"`), constant and 0.1 V higher while `InTrial` is on;
- an Epsych2 session with one trial per `InTrial` interval, starting 65 s before the recording as in the lab (parameters `TrialType`, `Depth`, `StimDelay`, a response code and latency);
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
T.units(1).samples          % the injected spike samples (ground truth, 1-based rows)
T.artifacts                 % [k x 2] seconds
T.trials                    % the trial onsets and offsets that were written
T.expectedCuts              % cuts that make the pairing come out clean
```

`Format="one-file-per-signal"`, `Format="binary"`, the three Open Ephys formats and `Format="tdt"` write the same data in the other layouts, which is how the readers are tested against each other. For Open Ephys, `Parts=k` splits the session into *k* recordings, and `T.events` is then what an Open Ephys reader sees: intervals split at the boundaries, and a line already high when a recording starts is lost where the format cannot know it. The Open Ephys sample count is a multiple of 1024, the TDT one of 256. `T.lineNames` holds the `Signals.LineNames` entries for those formats (`TTL4=InTrial`, `PC3_=InTrial`). `makeSyntheticProbe(nChan, ...)` builds a matching probe map (multi-shank linear, sites staggered in x).

Other options: `Design` (a `SyntheticDesign`, below), `AcqTime`, `Probe` / `ProbeFile` / `WriteProbe`, `WriteManifest` and `PreviewOnly` (write nothing; return at once what would be written, with the model). `T.designFile` is the `<Name>_synthetic.json` written next to the data.

The truth in `T` is what makes the data useful. Each element of `T.units` says how the unit was built, so what a PSTH should show is known:

```matlab
u = T.units(2);
u.modulation                % "driven" | "suppressed" | "none"
u.event, u.edge, u.gain     % "Stim", "onset", 5: the rate is baselineHz x gain ...
u.latencyMs, u.durationMs   % ... from 20 to 220 ms after the edge
u.eventTimes                % the edges it responds to, seconds
```

## Designing the data

The generator separates **what** the recording holds from **when** the events happen:

| Piece | What it is |
| --- | --- |
| [`SyntheticDesign`](API-SyntheticDesign) | the neural signals: a table of units (channel, trough amplitude, baseline rate; a line and edge to respond to, with latency, duration and gain; an Epsych2 parameter that scales the response), a table of event-locked evoked potentials (a raised-cosine deflection on one channel or all) and the background (`NoiseUV` white noise, a `SineUV` 2 Hz sine). `SyntheticDesign.builtIn(nChannels)` is what the generator writes by default; `save` / `load` keep a design as JSON; `validate(lineNames, paramNames, nChannels)` lists the rows that cannot be generated |
| `syntheticTaskSchedule` | the built-in AM-detection task: the six lines and the trials of one session, drawn from the random stream, with a `Scenario` |
| `syntheticModel` | resolves a design against a schedule: spike trains, evoked potentials and artifacts. `makeSyntheticRecording` writes it, and `PreviewOnly=true` returns it without writing, which is what the Synthetic tab previews |

A unit fires as a Poisson process at `BaselineHz`. When its `Event` names a line, the rate is `BaselineHz × Gain` from `LatencyMs` to `LatencyMs + DurationMs` after every `Edge` (`"onset"` or `"offset"`) of that line: a step up (`Gain` above 1), down (below 1) or to silence (0). A `Parameter` scales the response by an Epsych2 trial parameter: the rate is `BaselineHz × (1 + (Gain − 1) × v)`, with `v` the trial's value normalized to 0..1 over the session.

```matlab
D = SyntheticDesign.builtIn(8);                          % 4 units and an evoked potential
u = SyntheticDesign.newUnit("tone", "Stim");             % 120 uV, x4 from 15 to 215 ms after Stim onset
u.Channel = 3;
u.Parameter = "Depth";                                   % the response grows with the AM depth
D.Units(end+1, :) = u;
D.LFP(end+1, :) = SyntheticDesign.newLFP("Stim", "late");   % -100 uV from 10 to 70 ms, every channel
issues = D.validate();                                   % empty when every row can be generated
T = makeSyntheticRecording("D:\scratch\SYN-01_260101_120000", Subject="SYN-01", NumChannels=8, Design=D);
```

The same seed and settings give the same data in every format. To know the right answer before writing anything, preview the model:

```matlab
Tp = makeSyntheticRecording("D:\scratch\preview", NumChannels=8, Design=D, PreviewOnly=true);   % writes nothing
tau = -0.1:0.01:0.4;
rate = Tp.model.expectedRate(2, tau);                    % unit 2's mean model rate (Hz), tau seconds from its events
```

The [Synthetic tab](Synthetic-Tab) edits a design in tables, previews it (the lines and every unit's spikes, a unit's raster and PSTH, an evoked potential around its events; the model's rate and mean are drawn dashed) and writes one dataset.

## Scoring detection

`benchmarkDetection` writes synthetic recordings whose truth is known (each unit's spike rows and template, each artifact period), runs spike detection over the whole recording and the automatic artifact detector, and scores them: per-unit recall with its SNR, per-channel precision, duplicate and noise-crossing rates, and artifact recall, coverage, edge errors and false intervals.

```matlab
R = benchmarkDetection(Seeds=1:3);                                       % default design and settings
d = EphysPipelineConfig.detectOptions(EphysPipelineConfig.defaults("Spikes"));
d.ThresholdScope = "recording";                                          % one threshold per channel from the whole recording
R = benchmarkDetection(DetectOptions=d);
disp(R.units); disp(R.summary)
```

The recordings hold units of the amplitudes you give (`AmplitudesUV`, default `[40 60 90 140 200]`) firing at `RateHz` (10 Hz) without events, over the generator's background (`NoiseUV`, `SineUV`) and its two artifacts. `ReportFile=` writes the result as JSON, with the code version.

The pipeline's detection settings remove a spike seen on neighboring sites (`Coincidence = "remove"`), which needs each channel's site. Give them as `SitePositions` in `DetectOptions`; otherwise they come from the recording's probe, and a benchmark recording has none, so every copy is kept, as the Spikes step does without a probe. `R.settings.coincidence` says, per seed, which `Coincidence` ran (`applied`) and why it differs from the one asked for (`note`).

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

The config enables behavior (matching and pairing), artifacts, signals (LFP, MUA, and AUX for the formats that have it) and spikes (threshold detection, with waveforms), with outputs next to each recording. Sorting is off, because it needs Python — but the ground-truth sorted output is already in each `kilosort4/`, so the [Review tab](Review-Tab), the dataset browser and the analysis module have sorted units to read.

## Using it in your own checks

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

The same works for the analyses: write a design whose answer you know, run the pipeline, and compare what comes out (a PSTH, an evoked potential, a detection) with `T.units` and the design.
