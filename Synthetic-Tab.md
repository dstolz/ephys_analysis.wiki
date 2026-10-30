<!-- Generated from documentation/EphysPipelineApp.md ("## Synthetic", "## Synthetic test project") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

<!-- toc -->
**Contents**

- [Synthetic](#synthetic)
- [Synthetic test project](#synthetic-test-project)

<!-- /toc -->

# Synthetic

This tab exists to create ground-truth data for testing the accuracy of the
pipeline and of the analyses that follow it, above all the time-locked ones.
The data is deliberately unrealistic: every signal is a simple shape the
designer sets, so the correct answer is known exactly. Running the pipeline
and the analyses on the synthetic recording and comparing their results with
the design shows whether, and how well, they recover what was put in.

It designs, previews and writes one synthetic dataset with
[`makeSyntheticRecording`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticRecording.m): a
recording, its Epsych2 session, ground-truth sorted output and a manifest.
The neural signals are a [`SyntheticDesign`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m);
the events they follow come from the built-in AM-detection task, drawn from
the seed (the six lines of the lab's rig). It is not a pipeline step.
**File → Create synthetic test project...** writes a whole project instead
([Synthetic test project](#synthetic-test-project)).

![The Synthetic tab after Preview](images/app-synthetic-tab.png)

**Built-in task**: **Trials** and **Scenario**, as in
[Synthetic test project](#synthetic-test-project).

**Recording**: format (the Intan layouts, the binary format, or an Open Ephys
session in the Binary, Open Ephys or NWB format), **Fs**, **Channels**,
**Seed** (the same seed and settings give the same data), **Subject**, **File
(s)** per `.rhd` file, **Noise (uV)** (the RMS of the white noise on every
channel), **Sine (uV)** (a 2 Hz sine on every channel, 0 = off), **Sorted
output** and **Artifacts** (a 150 ms noise burst and a 400 ms step that
saturates the ADC). The sine stands in for the ongoing LFP: the artifact
detector's threshold follows each channel's running RMS, and over white noise
alone it would flag every spike and evoked potential. Spike filtering removes
the sine, and an average over trials at random phases cancels it. A synthetic
probe is written with the dataset as `<Name>_probe.json`; the signals do not
depend on it.

**Units (spikes)**, one row per unit. A unit fires as a Poisson process (2 ms
dead time) at **Baseline (Hz)**, a fixed waveform (a negative Gaussian trough
of **Amplitude (uV)**, sigma 0.2 ms) on its **Channel** only. When **Event**
names a line, its rate is baseline × **Gain** from **Latency (ms)** to
Latency + **Duration (ms)** after every **Edge** (onset or offset) of that
line: a step up (Gain above 1), down (below 1) or to silence (0).
**Parameter** scales the response by an Epsych2 trial parameter: the rate is
baseline × (1 + (Gain − 1) × v), v the trial's value normalized to 0..1 over
the session. Events outside any trial respond fully. **Add unit**,
**Remove** (the selected rows), **Built-in design** (makeSyntheticRecording's
default for the channel count: units spread over the channels, half of them
×5 from 20 to 220 ms after Stim's onset, the third silenced from 0 to 500 ms,
and an evoked potential) and **Clear**.

**Evoked potentials (LFP)**, one row per potential, each locked to a line's
edges: a raised-cosine deflection of **Amplitude (uV)** (signed) that starts
**Latency (ms)** after the **Edge** and lasts **Duration (ms)**, peaking
halfway through, on **Channel** (NaN = every channel). **Parameter** scales
the amplitude as for units. **Add evoked** and **Remove** (the selected rows)
edit the list.

**Output**: **Folder** (blank: `<project root>_synthetic` next to the
project), **Load design...** / **Save design...** (JSON,
`SyntheticDesign.save` / `load`).

**Preview** runs `makeSyntheticRecording` with `PreviewOnly=true`, the same
options Generate passes, so it shows the spikes that are then written:

- the lines and every unit's spikes over **From (s)** for **Span** s,
  artifacts shaded, a linked unit's ticks in its line's color;
- the **Unit** box's unit: a raster around its event's edges (up to 150
  events) and a PSTH, the model's rate dashed. A unit with no event is shown
  around the trial line's onsets;
- the **LFP** box's evoked potential on its channel (the first, when on every
  channel) around up to 20 of its events: single events gray, their mean
  black, the model's mean dashed. The gray single events are drawn with fresh
  noise each time, so only their mean and the model match what is written.

The generator seeds MATLAB's random numbers with **Seed** and puts the
caller's generator back afterwards.

**Generate...** checks the design against the task's lines and parameters,
confirms the folder and the size, and writes
`<Folder>\<Subject>\<Subject>_<yymmdd>_<HHmmss>` (Open Ephys formats:
`<Subject>_<yyyy-MM-dd>_<HH-mm-ss>`), named from the recording's start, two
minutes ago. A folder that already holds a synthetic dataset is replaced only
after a second confirmation; another non-empty one is refused. A dataset
written under the project root is scanned in at once and made active. Every
dataset also holds `<Name>_synthetic.json`: the seed, the scenario and the
design.

The same from the command line:

```matlab
D = SyntheticDesign();
u = SyntheticDesign.newUnit("tone", "Stim");             % x 4 from 15 to 215 ms after Stim onset
u.Parameter = "Depth";                                   % grows with the AM depth
D.Units = u;
D.LFP = SyntheticDesign.newLFP("Stim");                  % -100 uV from 10 to 70 ms, every channel
T = makeSyntheticRecording("D:\scratch\SYN-01_260101_120000", Subject="SYN-01", Design=D);
```

The settings and the design are preferences.

---

# Synthetic test project

**File → Create synthetic test project...** writes a project that exercises
every step without real data or Python, then opens its config and scans it.
It asks for a parent folder (the project goes into a `synthetic_ephys`
subfolder there; an existing one is replaced only after confirmation, and
only when this tool wrote it), a size: **Standard** (30 kHz, 16 channels,
12 trials per session, about 250 MB) or **Small** (20 kHz, 8 channels, 6
trials, about 40 MB), and a recording format: **Intan RHX**, or an Open Ephys
GUI session in the **Binary**, **Open Ephys** or **NWB** format (session
folders `SYNTH-01_<yyyy-MM-dd>_<HH-mm-ss>` holding `Record Node 101`, channels
`CH1..`, TTL lines named by the config's `Signals.LineNames`). The same thing
from the command line:

```matlab
S = makeSyntheticProject("D:\scratch\synthetic_ephys");          % Preset="small" for the small one
app.createSyntheticProject("D:\scratch\synthetic_ephys");        % write, open the config and scan, in an app
```

What is written ([`makeSyntheticProject`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticProject.m),
one recording per scenario with
[`makeSyntheticRecording`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticRecording.m)):

| Item | Contents |
| --- | --- |
| recordings `SYNTH-01/SYNTH-01_<yymmdd>_<HHMMSS>/` | Intan RHX-style `*.rhd` files (30 s each) on consecutive days holding the built-in design ([Synthetic](#synthetic)): 10 µV white noise, a 100 µV 2 Hz sine, a −150 µV evoked potential on every channel 20–70 ms after each Stim onset, units of a fixed waveform on one channel each (half ×5 from 20 to 220 ms after Stim onset, one silenced from 0 to 500 ms), two artifacts (one saturating the ADC); the lab's six digital lines `Trough`, `Platform`, `Stim`, `InTrial`, `RespWindow`, `Commutator`; three accelerometer inputs at Fs/4, constant and 0.1 V higher while `InTrial` is on |
| Epsych2 session `SYNTH-01_<yymmdd>T<HHMMSS>.mat` | in the recording folder, starting 65 s before the recording as in the lab: `Data` (one trial per `InTrial` interval, with `TrialType`, `Depth`, `StimDelay`, `RespCode`, `RespLatency`, `TrialIndex`, `computerTimestamp`, ...) and `Info` |
| `kilosort4/` | the ground-truth units as Kilosort4 / phy files (plus a noise cluster), where a sorting run would put them, so the Review tab and the analysis of sorted units work without a sorting run |
| `<Name>_manifest.json` | the session and the probe already associated |
| `SYNTH-01_probe.json`, `synthetic_pipeline.json`, `README.txt` | a probe map for the channel count; a config with behavior (matching + pairing), artifacts, signals (LFP, MUA, AUX), and spikes (threshold detection, with waveforms) enabled, outputs next to each recording, sorting and export off; what each dataset should show |

The four recordings differ in how they cover their session, so the
**Trials** tab has one case of each kind to review:

| Dataset | Scenario | Trials vs `InTrial` intervals | Resolution on the Trials tab |
| --- | --- | --- | --- |
| 1 | `clean` | equal | approve as is (Auto approve does it) |
| 2 | `late-start` | the recording started 1.2 s into trial 3: trials 1-2 have no interval, interval 1 is partial (begins at sample 1) | cut 3 trials and 1 interval from the start (cutting 2 trials pairs trial 3 with the partial interval) |
| 3 | `early-stop` | the recording stopped in the middle of trial N-2: the last interval is partial, trials N-1 and N have none | cut 3 trials and 1 interval from the end |
| 4 | `spurious` | a 40 ms `InTrial` pulse before the first trial | cut 1 interval from the start |

`makeSyntheticProject` also takes `Scenarios`, `Format`
(`"one-file-per-signal"`, `"binary"`, `"openephys-binary"`,
`"openephys-legacy"`, `"openephys-nwb"`, `"tdt"`: TDT Synapse blocks
`<Subject>-<yyMMdd>-<HHmmss>` at 24414.0625 Hz, or 12207.03125 Hz for the small
preset, the lines as epoc stores `PC0_`, `PC1_`, ... named by
`Signals.LineNames`, no AUX; function only, not offered by the app's menu), `Parts` (Open Ephys: recordings per
session, each boundary in an inter-trial interval), `Fs`, `NumChannels`, `NumTrials`,
`FileSeconds`, `Seed`, `InvertedLines` (lines written active-low), `SortedOutput`,
`Artifacts` and `Overwrite`; its result holds the truth of every dataset
(events, trials, units, artifacts, the expected cuts).

Using synthetic data from scripts and in tests: [Synthetic test data](Synthetic-Test-Data).
