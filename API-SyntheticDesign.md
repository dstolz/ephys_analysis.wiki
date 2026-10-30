`SyntheticDesign` says what a synthetic recording holds, apart from when its events happen: one row per spiking **unit** (peak channel, amplitude, baseline rate, and how its rate changes around the onset or offset of a digital line, optionally scaled by an Epsych2 trial parameter), one row per event-locked **LFP** component (an oscillation, phase-locked or induced, or an evoked potential, spread over the channels by a profile) and the **background** (ongoing rhythms, 1/f-like and white noise, line noise). The events come from a schedule: the built-in AM-detection task (`syntheticTaskSchedule`). `syntheticModel` resolves a design against a schedule into spike trains, LFP and the signal, and `makeSyntheticRecording(..., Design=D)` writes it. The pipeline app's [Synthetic tab](Synthetic-Tab) edits a design, previews exactly what will be written and generates the dataset; [Synthetic test data](Synthetic-Test-Data) covers the scripted side.

```matlab
D = SyntheticDesign.builtIn(16);                    % what makeSyntheticRecording writes by default
issues = D.validate(["Stim" "InTrial"], "Depth", 16);
D.save("design.json");  D2 = SyntheticDesign.load("design.json");
```

**Source:** [`pipeline/SyntheticDesign.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m). Tested by [`test_SyntheticGenerator.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_SyntheticGenerator.m).

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/SyntheticDesign.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [SyntheticDesign.SyntheticDesign](#syntheticdesignsyntheticdesign)
  - [SyntheticDesign.builtIn](#syntheticdesignbuiltin)
  - [SyntheticDesign.fromStruct](#syntheticdesignfromstruct)
  - [SyntheticDesign.lfpTable](#syntheticdesignlfptable)
  - [SyntheticDesign.load](#syntheticdesignload)
  - [SyntheticDesign.newLFP](#syntheticdesignnewlfp)
  - [SyntheticDesign.newUnit](#syntheticdesignnewunit)
  - [SyntheticDesign.save](#syntheticdesignsave)
  - [SyntheticDesign.toStruct](#syntheticdesigntostruct)
  - [SyntheticDesign.unitTable](#syntheticdesignunittable)
  - [SyntheticDesign.usedLines](#syntheticdesignusedlines)
  - [SyntheticDesign.usedParameters](#syntheticdesignusedparameters)
  - [SyntheticDesign.validate](#syntheticdesignvalidate)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `NoiseUV` | `(1,1) double` = `10` |  |  |
| `SineUV` | `(1,1) double` = `100` |  |  |
| `Units` | `table` = `SyntheticDesign.unitTable(0)` |  |  |
| `LFP` | `table` = `SyntheticDesign.lfpTable(0)` |  |  |
| `Edges` | = `["onset" "offset"]` | Constant |  |
| `SineHz` | = `2` | Constant |  |
| `UnitColumns` | = `["Name" "Channel" "AmplitudeUV" "BaselineHz" "Event" "Edge" "Gain" "LatencyMs" "DurationMs" "Parameter"]` | Constant |  |
| `LFPColumns` | = `["Name" "Channel" "AmplitudeUV" "Event" "Edge" "LatencyMs" "DurationMs" "Parameter"]` | Constant |  |
| `FileSchema` | = `"ephys-synthetic-design/2"` | Constant |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = SyntheticDesign()`](#syntheticdesignsyntheticdesign) | What a synthetic recording holds: units, evoked potentials, noise and a sine. *(no explicit constructor)* |

#### Public methods

| Method | Description |
| --- | --- |
| [`file = save(obj, file)`](#syntheticdesignsave) | Write the design as JSON (NaN kept as "NaN"). |
| [`s = toStruct(obj)`](#syntheticdesigntostruct) | Plain struct for JSON / preferences (tables as struct arrays). |
| [`lines = usedLines(obj)`](#syntheticdesignusedlines) | The digital lines the units and evoked potentials are linked to. |
| [`params = usedParameters(obj)`](#syntheticdesignusedparameters) | The Epsych2 parameters that scale a response. |
| [`issues = validate(obj, lineNames, paramNames, nChannels)`](#syntheticdesignvalidate) | Problems with the design for a schedule and a recording. |

#### Static methods

| Method | Description |
| --- | --- |
| [`D = builtIn(nChannels, opts)`](#syntheticdesignbuiltin) | The design makeSyntheticRecording writes by default. |
| [`D = fromStruct(s)`](#syntheticdesignfromstruct) | Inverse of toStruct (also accepts what jsondecode returns). |
| [`T = lfpTable(n)`](#syntheticdesignlfptable) | N evoked-potential rows: every channel, -100 uV over 100 ms, no event yet. |
| [`D = load(file)`](#syntheticdesignload) | Read a design written by save. |
| [`T = newLFP(event, name)`](#syntheticdesignnewlfp) | One evoked potential on every channel: -100 uV from 10 to 70 ms after EVENT's onset. |
| [`T = newUnit(name, event)`](#syntheticdesignnewunit) | One unit row on channel 1, driven x 4 from 15 to 215 ms after EVENT's onset. |
| [`T = unitTable(n)`](#syntheticdesignunittable) | N unit rows: channel 1, 100 uV, 5 Hz, no event, no modulation. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `T = normalizeTable(T, kind)` | private, Static | Columns in order, with the types of unitTable / lfpTable. |

#### Method details

##### SyntheticDesign.SyntheticDesign

```matlab
obj = SyntheticDesign()
```

What a synthetic recording holds: units, evoked potentials, noise and a sine.

Source: [pipeline/SyntheticDesign.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/SyntheticDesign.m)

<details><summary>Help text</summary>

```text
  A SyntheticDesign describes the neural signals makeSyntheticRecording
  writes, independently of when the events happen (the built-in task,
  syntheticTaskSchedule). The signals are deliberately simple, so that
  what the pipeline and the analyses should recover is exact:

    Units    one row per spiking unit: a fixed waveform (a negative
             Gaussian trough of AmplitudeUV, sigma 0.2 ms) on its
             Channel only, fired as a Poisson process (2 ms dead time)
             at BaselineHz. When Event names a digital line, the rate is
             BaselineHz x Gain from LatencyMs to LatencyMs + DurationMs
             after every Edge ("onset" | "offset") of that line: a
             step up (Gain > 1) or down (Gain < 1, 0 = silent).
    LFP      one row per evoked potential locked to a line's edges: a
             raised-cosine deflection of AmplitudeUV (signed) that
             starts LatencyMs after the edge, peaks halfway through and
             ends DurationMs later, on Channel or (NaN) every channel.
    NoiseUV  RMS of the white Gaussian noise on every channel.
    SineUV   amplitude of a 2 Hz sine on every channel (SineHz; 0 =
             off). It stands in for the ongoing LFP, so that detectors
             whose thresholds follow the background (the artifact
             detector's running RMS) behave as on real recordings
             instead of flagging every spike and evoked potential.
             The spike band removes it; event-locked averages over
             trials at random phases cancel it.

  Unit columns
    Name         unique label
    Channel      the channel it is on (1-based)
    AmplitudeUV  trough amplitude (> 0)
    BaselineHz   rate away from its responses
    Event        digital line it responds to; "" = none
    Edge         "onset" | "offset"
    Gain         rate multiplier inside the response window
    LatencyMs    edge to response start (may be negative)
    DurationMs   response length (> 0)
    Parameter    Epsych2 trial parameter that scales the response; ""
                 = none. The rate is then BaselineHz x (1 + (Gain - 1)
                 x v), v the trial's value normalized to 0..1 over the
                 session; events outside any trial respond fully

  LFP columns
    Name, Event, Edge, LatencyMs, DurationMs, Parameter  as for units
                 (Event is required; Parameter scales the amplitude)
    Channel      the channel it is on; NaN = every channel
    AmplitudeUV  peak amplitude, signed (negative = negative-going)

  Usage
    D = SyntheticDesign.builtIn(16);        % what makeSyntheticRecording writes by default
    D.Units(end+1, :) = SyntheticDesign.newUnit("tone", "Stim");
    D.LFP(end+1, :) = SyntheticDesign.newLFP("Stim");
    issues = D.validate(["Stim" "InTrial"], "Depth", 16);
    D.save("design.json"); D2 = SyntheticDesign.load("design.json");

  See also makeSyntheticRecording, syntheticModel, syntheticTaskSchedule.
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
  units at 5 Hz, spread over the channels, their amplitudes
  evenly from 200 down to 60 uV. Every second unit is driven
  (x 5) from 20 to 220 ms after Event's onset (default "Stim"),
  the third is silenced (Gain 0) from 0 to 500 ms after it, the
  rest are unmodulated; and an evoked potential of -150 uV on
  every channel from 20 to 70 ms after the onset (peak at 45 ms).
```

</details>

##### SyntheticDesign.fromStruct

```matlab
D = fromStruct(s)
```

Inverse of toStruct (also accepts what jsondecode returns).

##### SyntheticDesign.lfpTable

```matlab
T = lfpTable(n)
```

N evoked-potential rows: every channel, -100 uV over 100 ms, no event yet.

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
T = newLFP(event, name)
```

One evoked potential on every channel: -100 uV from 10 to 70 ms after EVENT's onset.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `event` | `(1,1) string` | `""` |  |
| `name` | `(1,1) string` | `"evoked"` |  |

##### SyntheticDesign.newUnit

```matlab
T = newUnit(name, event)
```

One unit row on channel 1, driven x 4 from 15 to 215 ms after EVENT's onset.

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

N unit rows: channel 1, 100 uV, 5 Hz, no event, no modulation.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `n` | `(1,1) double` | `0` | `mustBeInteger, mustBeNonnegative` |

##### SyntheticDesign.usedLines

```matlab
lines = usedLines(obj)
```

The digital lines the units and evoked potentials are linked to.

##### SyntheticDesign.usedParameters

```matlab
params = usedParameters(obj)
```

The Epsych2 parameters that scale a response.

##### SyntheticDesign.validate

```matlab
issues = validate(obj, lineNames, paramNames, nChannels)
```

Problems with the design for a schedule and a recording.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `lineNames` |  | `[]` |  |
| `paramNames` |  | `[]` |  |
| `nChannels` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ISSUES = D.validate(LINENAMES, PARAMNAMES, NCHANNELS) lists
  (string, one per problem, empty when none) rows that cannot be
  generated: unknown lines or parameters, channels beyond
  NCHANNELS, bad numbers. Pass [] for a check to skip it.
```

</details>
