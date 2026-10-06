`SyntheticDesign` says what a synthetic recording holds, apart from when its events happen: one row per spiking **unit** (peak channel, amplitude, baseline rate, and how its rate changes around the onset or offset of a digital line, optionally scaled by an Epsych2 trial parameter), one row per event-locked **LFP** component (an oscillation, phase-locked or induced, or an evoked potential, spread over the channels by a profile) and the **background** (ongoing rhythms, 1/f-like and white noise, line noise). The events come from a schedule: the built-in AM-detection task (`syntheticTaskSchedule`) or a real Epsych2 session (`syntheticSessionSchedule`). `syntheticModel` resolves a design against a schedule into spike trains, LFP and the signal, and `makeSyntheticRecording(..., Design=D)` writes it. The pipeline app's [Synthetic tab](Synthetic-Tab) edits a design, previews exactly what will be written and generates the dataset; [Synthetic test data](Synthetic-Test-Data) covers the scripted side.

```matlab
D = SyntheticDesign.builtIn(16);                    % what makeSyntheticRecording writes by default
issues = D.validate(["Stim" "InTrial"], "Depth", 16);
D.save("design.json");  D2 = SyntheticDesign.load("design.json");
```

**Source:** [`pipeline/SyntheticDesign.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m). Tested by [`test_SyntheticGenerator.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_SyntheticGenerator.m).

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/SyntheticDesign.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m)

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Background` | `(1,1) struct` = `SyntheticDesign.defaultBackground()` |  |  |
| `Units` | `table` = `SyntheticDesign.unitTable(0)` |  |  |
| `LFP` | `table` = `SyntheticDesign.lfpTable(0)` |  |  |
| `Edges` | = `["onset" "offset"]` | Constant |  |
| `Shapes` | = `["sustained" "transient" "phasic-tonic"]` | Constant |  |
| `Kinds` | = `["oscillation" "evoked"]` | Constant |  |
| `Profiles` | = `["uniform" "superficial" "middle" "deep" "reversal"]` | Constant |  |
| `Tunings` | = `["increasing" "decreasing"]` | Constant |  |
| `UnitColumns` | = `["Name" "Channel" "AmplitudeUV" "WidthMs" "BaselineHz" "Event" "Edge" "Shape" "Gain" "LatencyMs" "DurationMs" "JitterMs" …` | Constant |  |
| `LFPColumns` | = `["Name" "Kind" "Event" "Edge" "FrequencyHz" "AmplitudeUV" "LatencyMs" "DurationMs" "RiseMs" "PhaseLocked" "Profile" "Jit …` | Constant |  |
| `FileSchema` | = `"ephys-synthetic-design/1"` | Constant |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = SyntheticDesign()`](#syntheticdesignsyntheticdesign) | What a synthetic recording holds: units, event-linked LFP, background. *(no explicit constructor)* |

#### Public methods

| Method | Description |
| --- | --- |
| [`file = save(obj, file)`](#syntheticdesignsave) | Write the design as JSON (NaN kept as "NaN"). |
| [`s = toStruct(obj)`](#syntheticdesigntostruct) | Plain struct for JSON / preferences (tables as struct arrays). |
| [`lines = usedLines(obj)`](#syntheticdesignusedlines) | The digital lines the units and LFP components are linked to. |
| [`params = usedParameters(obj)`](#syntheticdesignusedparameters) | The Epsych2 parameters that scale a response. |
| [`issues = validate(obj, lineNames, paramNames, nChannels, Fs)`](#syntheticdesignvalidate) | Problems with the design for a schedule and a recording. |

#### Static methods

| Method | Description |
| --- | --- |
| [`D = builtIn(nChannels, opts)`](#syntheticdesignbuiltin) | The design makeSyntheticRecording writes by default. |
| [`B = defaultBackground()`](#syntheticdesigndefaultbackground) |  |
| [`D = fromStruct(s)`](#syntheticdesignfromstruct) | Inverse of toStruct (also accepts what jsondecode returns). |
| [`T = lfpTable(n)`](#syntheticdesignlfptable) | N LFP rows (phase-locked oscillations, no event yet). |
| [`D = load(file)`](#syntheticdesignload) | Read a design written by save. |
| [`T = newLFP(kind, event, name)`](#syntheticdesignnewlfp) | One LFP row: a 40 Hz phase-locked oscillation or an evoked potential on EVENT. |
| [`T = newUnit(name, event)`](#syntheticdesignnewunit) | One unit row with a typical sensory response to EVENT. |
| [`T = unitTable(n)`](#syntheticdesignunittable) | N unit rows with neutral values (no event, no modulation). |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `T = normalizeTable(T, kind)` | private, Static | Columns in order, with the types of unitTable / lfpTable. |

#### Method details

##### SyntheticDesign.SyntheticDesign

```matlab
obj = SyntheticDesign()
```

What a synthetic recording holds: units, event-linked LFP, background.

Source: [pipeline/SyntheticDesign.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m)

<details><summary>Help text</summary>

```text
  A SyntheticDesign describes the neural signals makeSyntheticRecording
  writes, independently of when the events happen (the schedule: the
  built-in task, or an Epsych2 session, see syntheticSessionSchedule):

    Units       one row per spiking unit. A unit fires at BaselineHz and,
                when Event names a digital line, changes its rate around
                every Edge ("onset" | "offset") of that line: from
                LatencyMs after the edge, for DurationMs, the rate is
                BaselineHz x (1 + (Gain - 1) x envelope), the envelope
                given by Shape. Gain > 1 excites, Gain < 1 suppresses.
    LFP         one row per LFP component locked to a line's edges: an
                "oscillation" (FrequencyHz, AmplitudeUV, a Tukey
                envelope with RiseMs ramps; PhaseLocked = the same phase
                on every event, so it survives averaging, else a random
                phase: induced power only) or an "evoked" potential (an
                alpha function peaking RiseMs after the latency, signed
                AmplitudeUV), spread over the channels by Profile.
    Background  ongoing LFP rhythms, 1/f-like and white noise, line noise

  Unit columns
    Name         unique label
    Channel      peak channel (1-based); NaN = spread the units evenly
    AmplitudeUV  trough amplitude on the peak channel; NaN = random 60-200
    WidthMs      trough width (Gaussian sigma); NaN = random 0.15-0.3
    BaselineHz   rate away from events; NaN = random 1.5-8
    Event        digital line the unit responds to; "" = none
    Edge         "onset" | "offset"
    Shape        "sustained" (flat for DurationMs) | "transient" (a
                 raised-cosine bump over DurationMs) | "phasic-tonic"
                 (a bump over the first 30 % over a plateau at 40 %)
    Gain         rate multiplier at the envelope's peak; NaN = random 2-5
    LatencyMs    edge to response start (may be negative)
    DurationMs   response length; NaN = as long as the line's interval
    JitterMs     SD of the latency from event to event
    Parameter    Epsych2 trial parameter that scales the response; ""
                 = none. The response is scaled by the trial's value
                 normalised to 0..1 over the session (Tuning
                 "increasing") or by 1 minus that ("decreasing");
                 events outside any trial respond fully
    Tuning       "increasing" | "decreasing"

  LFP columns
    Name, Event, Edge, LatencyMs, JitterMs, Parameter, Tuning  as for units
    Kind         "oscillation" | "evoked"
    FrequencyHz  oscillation frequency (ignored for "evoked")
    AmplitudeUV  peak amplitude on the profile's peak channel; signed
                 for "evoked" (negative = a negative-going potential)
    DurationMs   oscillation: its length, NaN = the line's interval;
                 evoked: the window it is drawn in, NaN = 8 x RiseMs
    RiseMs       oscillation: envelope ramp; evoked: time to peak
    PhaseLocked  oscillation: the same phase on every event
    Profile      over the probe's depth (site y): "uniform" |
                 "superficial" | "middle" | "deep" | "reversal" (the
                 sign flips at mid depth, as across a dipole), scaled
                 so the largest channel has gain 1

  Background fields
    RhythmScale  x the 1.7 / 7.3 / 12.5 Hz rhythms (120 / 60 / 25 uV); 0 = off
    PinkUV       RMS of the slow (4 Hz low-passed) noise
    NoiseUV      RMS of the white noise
    LineNoiseUV  line-noise amplitude (its 3rd harmonic at 30 %)
    LineFreqHz   50 | 60

  Usage
    D = SyntheticDesign.builtIn(16);        % what makeSyntheticRecording writes by default
    D.Units(end+1, :) = SyntheticDesign.newUnit("tone", "Stim");
    D.LFP(end+1, :) = SyntheticDesign.newLFP("oscillation", "Stim");
    issues = D.validate(["Stim" "InTrial"], "Depth", 16);
    D.save("design.json"); D2 = SyntheticDesign.load("design.json");

  See also makeSyntheticRecording, syntheticModel,
  syntheticSessionSchedule, syntheticTaskSchedule.
```

</details>

##### SyntheticDesign.builtIn

```matlab
D = builtIn(nChannels, opts)
```

The design makeSyntheticRecording writes by default.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `nChannels` | `(1,1) double` | `16` | `mustBeInteger, mustBePositive` |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Event` | `(1,1) string` | `"Stim"` |  |

<details><summary>Help text</summary>

```text
  D = SyntheticDesign.builtIn(NCHANNELS) has max(2, round(NCHANNELS/2))
  units spread over the channels with random amplitudes, widths
  and rates: every second unit is driven while Event (default
  "Stim") is on (a random 2-5 fold gain), the third is suppressed
  to 30 %, the rest are unmodulated; and an evoked potential
  (-150 uV, 45 ms to peak) at mid depth on the line's onset.
```

</details>

##### SyntheticDesign.defaultBackground

```matlab
B = defaultBackground()
```

##### SyntheticDesign.fromStruct

```matlab
D = fromStruct(s)
```

Inverse of toStruct (also accepts what jsondecode returns).

##### SyntheticDesign.lfpTable

```matlab
T = lfpTable(n)
```

N LFP rows (phase-locked oscillations, no event yet).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `n` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |

##### SyntheticDesign.load

```matlab
D = load(file)
```

Read a design written by save.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

##### SyntheticDesign.newLFP

```matlab
T = newLFP(kind, event, name)
```

One LFP row: a 40 Hz phase-locked oscillation or an evoked potential on EVENT.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `kind` | `(1,1) string` | `"oscillation"` | `mustBeMember(kind, ["oscillation" "evoked"])` |
| `event` | `(1,1) string` | `""` |  |
| `name` | `(1,1) string` | `""` |  |

##### SyntheticDesign.newUnit

```matlab
T = newUnit(name, event)
```

One unit row with a typical sensory response to EVENT.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | `"u1"` |  |
| `event` | `(1,1) string` | `""` |  |

##### SyntheticDesign.save

```matlab
file = save(obj, file)
```

Write the design as JSON (NaN kept as "NaN").

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

##### SyntheticDesign.toStruct

```matlab
s = toStruct(obj)
```

Plain struct for JSON / preferences (tables as struct arrays).

##### SyntheticDesign.unitTable

```matlab
T = unitTable(n)
```

N unit rows with neutral values (no event, no modulation).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `n` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |

##### SyntheticDesign.usedLines

```matlab
lines = usedLines(obj)
```

The digital lines the units and LFP components are linked to.

##### SyntheticDesign.usedParameters

```matlab
params = usedParameters(obj)
```

The Epsych2 parameters that scale a response.

##### SyntheticDesign.validate

```matlab
issues = validate(obj, lineNames, paramNames, nChannels, Fs)
```

Problems with the design for a schedule and a recording.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `lineNames` |  | `[]` |  |
| `paramNames` |  | `[]` |  |
| `nChannels` |  | `[]` |  |
| `Fs` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ISSUES = D.validate(LINENAMES, PARAMNAMES, NCHANNELS, FS) lists
  (string, one per problem, empty when none) rows that cannot be
  generated: unknown lines or parameters, channels beyond
  NCHANNELS, frequencies at or above FS/2, bad numbers. Pass []
  for a check to skip it.
```

</details>
