The repository can generate a complete, realistic project: recordings with spiking units and artifacts, Epsych2 sessions, ground-truth sorted output, a probe map and a ready config. Use it to learn the app, to try a change, or as fixtures in your own tests. No real data and no Python are needed.

```matlab
S = makeSyntheticProject("D:\scratch\synthetic_ephys");            % about 250 MB
S = makeSyntheticProject("D:\scratch\synth_small", Preset="small"); % about 40 MB
```

In the app: **File → Create synthetic test project...**, which asks for the recording format (Intan RHX, or an Open Ephys session in the Binary, Open Ephys or NWB format), writes the project, opens its config and scans it ([Quick start](Quick-Start)). From a script, `makeSyntheticProject(root, Format="openephys-binary")` does the same for Open Ephys.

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
      └─ kilosort4/si/sorter_output/       ground-truth units as Kilosort4 / phy output
```

With an Open Ephys `Format`, each recording is an Open Ephys GUI session instead: the folder is named as the GUI names it (`SYNTH-01_<yyyy-MM-dd>_<HH-mm-ss>`) and holds `Record Node 101/` in the chosen record engine, with channels `CH1`… and lines `TTL1`…`TTL6`. The config then sets `Project.NamePattern` to `OpenEphysReader.DefaultNamePattern` and names the lines with `Signals.LineNames` (`TTL1=Trough`, `TTL2=Platform`, `TTL3=Stim`, `TTL4=InTrial`, …).

Each recording holds:

- LFP rhythms with a depth profile, 1/f-like and white noise, 60 Hz line noise and a stimulus-evoked potential;
- spiking units with realistic waveforms spread over neighbouring sites;
- two artifacts, one saturating the ADC;
- the lab's six digital lines: `Trough`, `Platform`, `Stim`, `InTrial` (the trial line), `RespWindow`, `Commutator`;
- three accelerometer inputs at a quarter of the amplifier rate;
- an Epsych2 session with one trial per `InTrial` interval, starting before the recording as in the lab.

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
| `Format` | `"traditional"` | `"traditional"`, `"one-file-per-signal"`, `"binary"`, `"openephys-binary"`, `"openephys-legacy"` or `"openephys-nwb"` |
| `Parts` | `1` | Open Ephys formats only: recordings per session (recording stopped and restarted, 2 s apart, each boundary between trials) |
| `Fs`, `NumChannels`, `NumTrials`, `FileSeconds` | from the preset | override it |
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

`Format="one-file-per-signal"`, `Format="binary"` and the three Open Ephys formats write the same data in the other layouts, which is how the readers are tested against each other. For Open Ephys, `Parts=k` splits the session into *k* recordings, and `T.events` is then what an Open Ephys reader sees: intervals split at the boundaries, and a line already high when a recording starts is lost where the format cannot know it. The Open Ephys sample count is a multiple of 1024. `makeSyntheticProbe(nChan, ...)` builds a matching probe map (multi-shank linear, sites staggered in x).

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

The config enables behavior (matching and pairing), artifacts, signals (LFP, MUA, AUX), spikes (detected and sorted) and export (Chronux and FieldTrip), with outputs next to each recording. Sorting is off, because it needs Python — but the ground-truth sorted output is already there, so the Spikes (sorted), Export (units) and [Review](Review-Tab) steps all work.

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
