<!-- Generated from documentation/EphysPipelineApp.md ("## Synthetic", "## Synthetic test project") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Synthetic

Designs, previews and writes one synthetic dataset with
[`makeSyntheticRecording`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/makeSyntheticRecording.m): a
recording, a copy of its Epsych2 session, ground-truth sorted output and a
manifest. The neural signals are a [`SyntheticDesign`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m);
the events they follow come from a schedule. It is not a pipeline step.
**File → Create synthetic test project...** writes a whole project instead
([Synthetic test project](#synthetic-test-project)).

![The Synthetic tab after Preview, with the built-in task](images/app-synthetic-tab.png)

**Timing from** picks the schedule:

| Choice | Events | Session written |
| --- | --- | --- |
| Built-in task | the AM-detection task drawn from the seed (six lines as on the lab's rig; **Task trials**, **Scenario** as in [Synthetic test project](#synthetic-test-project)) | a synthetic one |
| Active dataset: recorded lines + Epsych2 session | the active dataset's own digital lines (read once with `digitalEvents`, cached next to its outputs), with its line polarity applied, at the same rows over the same length; its trials from its pairing, with the reviewed cuts | a copy of the dataset's session |
| Active dataset: Epsych2 session only | rebuilt from the session: each trial ends at its `computerTimestamp` and lasts **Trial (ms)**; the trial line is on for it, and each row of the lines table (**Line**, **Onset (ms)**, **Duration (ms)**) adds a line that goes on Onset ms after the trial starts (**Add line**, **Remove line**). All three are expressions over the trial's numeric parameters (`StimDelay + RespWinDelay`); blank = automatic: Stim, RespWindow and a Trough poke per response when the session has those parameters | a copy of the dataset's session |

The session copy keeps `Data` as saved; `Info` gets the tab's **Subject**, its
new file name and `Info.Synthetic` (the source file, subject and dataset). The
source is only read. **Load source** reads the schedule (a dataset source also
sets **Fs**, **Channels** and **Subject**, the session's subject + `-SYN`, to
the dataset's, and fills in the automatic lines); **Preview** and
**Generate...** load it first when needed. Choosing another active dataset
drops a loaded dataset schedule.

**Recording**: format (the Intan layouts, the binary format, or an Open Ephys
session in the Binary, Open Ephys or NWB format), **Fs**, **Channels**,
**Seed** (the same seed and settings give the same data), **Subject**, **File
(s)** per `.rhd` file, **Max (s)** (dataset sources: stop the recording early;
lines still on end at the last sample, so the pairing has a mismatch to
resolve, as when a recording is stopped early), **Sorted output** and
**Artifacts**. The sites are the dataset's probe (its own, else the config's
default) when it has enough of them, and that probe goes into the new
manifest; otherwise a synthetic probe is written as `<Name>_probe.json`. The
line under the fields says which.

**Units (spikes)**, one row per unit. A unit fires at **Baseline (Hz)**; when
**Event** names a line, its rate around every **Edge** (onset or offset) of
that line, from **Latency (ms)** for **Duration (ms)**, is baseline × (1 +
(**Gain** − 1) × envelope). **Shape** sets the envelope: sustained (flat), transient
(a raised-cosine bump) or phasic-tonic (a bump over the first 30 % on a 40 %
plateau). Gain above 1 excites, below 1 suppresses. **Jitter (ms)** is the SD
of the latency from event to event. **Parameter** scales the response by an
Epsych2 trial parameter, normalized to 0..1 over the session, rising or
falling with it (**Tuning**). Events outside any trial respond fully. **Channel**, **Amplitude (uV)**
and **Width (ms)** shape the waveform, spread over the neighbouring sites.
NaN means random (channel: spread the units evenly), drawn from the seed.
**Add unit**, **Remove** (the selected rows), **Built-in design**
(makeSyntheticRecording's default for the channel count: random units, half
driven by Stim, one suppressed, and an evoked potential) and **Clear**.

**Event-linked LFP**, one row per component, each locked to a line's edges:
an **oscillation** (**Freq (Hz)**, **Amplitude (uV)**, a Tukey envelope with
**Rise (ms)** ramps over **Duration (ms)**; **Locked** = the same phase on
every event, so it survives averaging; unticked, a random phase each time,
so only its power is event-locked) or an **evoked** potential (an alpha
function peaking **Rise (ms)** after the latency, signed amplitude). **Profile**
spreads it over the probe's depth (site `yc`): uniform, superficial, middle,
deep, or reversal (the sign flips at mid depth). **Parameter** / **Tuning**
scale the amplitude as for units. **Add oscillation**, **Add evoked** and
**Remove** (the selected rows) edit the list.

**Background**: the ongoing 1.7 / 7.3 / 12.5 Hz rhythms (× **Rhythms**),
the slow 1/f-like noise, the white noise and line noise (50 or 60 Hz).
**Output**: **Folder** (blank: `<project root>_synthetic` next to the
project), **Load design...** / **Save design...** (JSON,
`SyntheticDesign.save` / `load`).

**Preview** runs `makeSyntheticRecording` with `PreviewOnly=true`, the same
options Generate passes, so it shows the spikes that are then written:

- the lines and every unit's spikes over **From (s)** for **Span** s,
  artifacts shaded, a linked unit's ticks in its line's colour;
- the **Unit** box's unit: a raster around its event's edges (up to 150
  events, sorted by its parameter), and a PSTH split by that parameter's
  values, the model's rate dashed. A unit with no event is shown around the
  trial line's onsets;
- the **LFP** box's component on its peak channel around up to 20 of its
  events: single events grey, their mean black, the model's mean dashed and
  an oscillation's envelope dotted (an induced one averages away while its
  envelope does not). The grey single events are drawn with fresh noise
  each time, so only their mean and the model match what is written;
- the probe's sites coloured by the component's gain, the peak ringed.

The generator seeds MATLAB's random numbers with **Seed** and puts the
caller's generator back afterwards. A source whose config inverts a line
(`Trials.InvertedLines`) has that line written inverted too (not for the
Open Ephys formats), so the synthetic dataset reads the same under that config.

**Generate...** checks the design against the source's lines and parameters,
confirms the folder and the size, and writes
`<Folder>\<Subject>\<Subject>_<yymmdd>_<HHmmss>` (Open Ephys formats:
`<Subject>_<yyyy-MM-dd>_<HH-mm-ss>`), named from the recording's start: the
source dataset's, or two minutes ago for the task. A folder that already
holds a synthetic dataset is replaced only after a second confirmation;
another non-empty one is refused. A dataset written under the project root is
scanned in at once and made active. Every dataset also holds
`<Name>_synthetic.json`: the seed, the schedule's source and the design.

The same from the command line:

```matlab
ds = app.currentDataset();                               % or any EphysDataset with a BehaviorFile
S = syntheticSessionSchedule(ds);                        % its recorded lines + session (Timing="session": rebuilt)
D = SyntheticDesign();
u = SyntheticDesign.newUnit("tone", "Stim");             % phasic-tonic, gain 4, 15 ms latency
u.Parameter = "Depth";                                   % grows with the AM depth
D.Units = u;
D.LFP = SyntheticDesign.newLFP("oscillation", "Stim");   % 40 Hz, phase-locked
T = makeSyntheticRecording("D:\scratch\SYN-01_260101_120000", Subject="SYN-01", Session=S, Design=D);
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
| recordings `SYNTH-01/SYNTH-01_<yymmdd>_<HHMMSS>/` | Intan RHX-style `*.rhd` files (30 s each) on consecutive days: LFP rhythms with a depth profile, noise, 60 Hz, a stimulus-evoked potential, spiking units with waveforms spread over neighbouring sites, two artifacts (one saturating the ADC); the lab's six digital lines `Trough`, `Platform`, `Stim`, `InTrial`, `RespWindow`, `Commutator`; three accelerometer inputs at Fs/4 |
| Epsych2 session `SYNTH-01_<yymmdd>T<HHMMSS>.mat` | in the recording folder, starting 65 s before the recording as in the lab: `Data` (one trial per `InTrial` interval, with `TrialType`, `Depth`, `StimDelay`, `RespCode`, `RespLatency`, `TrialIndex`, `computerTimestamp`, ...) and `Info` |
| `kilosort4/` | the ground-truth units as Kilosort4 / phy files (plus a noise cluster), where a sorting run would put them, so Export (units), the Review tab and the analysis of sorted units work without a sorting run |
| `<Name>_manifest.json` | the session and the probe already associated |
| `SYNTH-01_probe.json`, `synthetic_pipeline.json`, `README.txt` | a probe map for the channel count; a config with behavior (matching + pairing), artifacts, signals (LFP, MUA, AUX), spikes (threshold detection, with waveforms) and export (Chronux + FieldTrip, with the units and the detections) enabled, outputs next to each recording, sorting off; what each dataset should show |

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
