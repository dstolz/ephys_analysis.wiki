The **Export** tab writes the processed data in shapes other tools take, one file per format you tick. The toolbox formats available so far are:

- `<Name>_chronux.mat`, shaped for [Chronux](http://chronux.org);
- `<Name>_fieldtrip.mat`, shaped for [FieldTrip](https://www.fieldtriptoolbox.org/).

More toolbox formats will be added; each gets its own checkbox here and its own file. Besides them, the tab writes the same data **organized by event**:

- `<Name>_epochs.mat`: one epoch per digital pulse or paired behavior trial, with a trial table, the signals cut around each onset and the spike times of each epoch. **Epochs to workspace** builds the same thing for one dataset straight into the MATLAB workspace, without writing a file.

The app only writes the files. No spectra or other analysis happen here, and no toolbox is needed to write them. The exports are independent: none is built from another.

![Export tab with its formats and its plan](images/app-export-tab.png)

## Settings

| Control | Meaning | Config field |
| --- | --- | --- |
| **Enable the Export step** | include this step in runs | `Export.Enabled` |
| **Chronux (&lt;Name&gt;_chronux.mat)**, **FieldTrip (&lt;Name&gt;_fieldtrip.mat)**, **Event epochs (&lt;Name&gt;_epochs.mat)** | the formats to write: one checkbox per format the pipeline knows | `Export.Formats` |
| **Signals** | which derived signals to include, e.g. `LFP, MUA`. Blank = every signal in the extract files (LFP, MUA, SPIKE, AUX) | `Export.Signals` |
| **Sorted units** + **Groups** (`good, mua`) | include the dataset's sorted units with these labels | `Export.IncludeUnits`, `Export.Groups` |
| **Detected spikes (from the Spikes step's file)** | include the threshold detections from `<Name>_spikes.mat` | `Export.IncludeDetected` |
| **Digital-input events** | include the digital-line events | `Export.IncludeEvents` |
| **Validate with FieldTrip when on the path** | check the FieldTrip structures with FieldTrip's own `ft_datatype_*` functions, when FieldTrip is installed | `Export.Validate` |
| **Output folder**, **Overwrite existing**, **MAT version** | as on the other step tabs | `Export.OutputDir`, `Overwrite`, `MatVersion` |

The **Signals**, **Sorted units**, **Detected spikes** and **Digital-input events** choices apply to every format, the epoch file included.

**Inputs.** The exports read the Signals step's extract files, `<Name>_extract_<TYPE>.mat` (or one `<Name>_extract.mat`), so run **Signals** first. Detected spikes come from the Spikes step's file. Units are read from the associated sorted output, and need a dataset name that matches the name pattern.

### Event epochs

The **Event epochs (EphysDataset.eventEpochs)** section sets how the epoch file (and **Epochs to workspace**) cuts the data. Nothing is averaged, smoothed or resampled: the epochs hold the same samples and spike times as the other exports.

| Control | Meaning | Config field |
| --- | --- | --- |
| **Events from:** | **digital-input line**: one epoch per pulse of a line. **paired behavior trials**: one epoch per trial of the Epsych2 session paired on the [Trials tab](Trials-Tab), with the session's columns (`TrialType`, response codes, …) in the trial table. A pairing that is not approved gives a warning | `Export.EpochSource` |
| line field | the digital line to epoch around; blank = the trial line (**Trial line** on the Trials tab), else the only line | `Export.EpochLine` |
| **Window (s):** | seconds before (negative) and after each onset; default −0.2 to 0.5 | `Export.EpochWindow` |
| **Past the end:** | an epoch whose window runs past the start or end of the recording: **pad with NaN** (default; the row is flagged `EpochComplete = false`), **drop the epoch**, or **error** | `Export.EpochIncomplete` |
| **NaN samples:** | an epoch holding `NaN` or `Inf` samples (blanked artifacts): **keep the epoch** (default), **drop the epoch**, or **error** | `Export.EpochNonFinite` |
| **Spike times:** | how each epoch's spike times are stamped: **0 at the onset** (default), **0 at the window start**, or on the **recording clock** | `Export.EpochSpikeTimeBase` |
| **samples:** | class of the epoched signals: **double** (default), **single**, or **as recorded**. The values themselves never change | `Export.EpochClass` |
| **onset rule:** | which sample an onset maps to: **event** (default), `round(t × Fs)`, the digital-input convention; **sample**, `round(t × Fs) + 1`, for times on a continuous time base | `Export.EpochOnsetRule` |
| **Epochs to workspace** | builds the epochs of the [active dataset](App-Overview#the-active-dataset-and-the-ticked-datasets) with these settings and puts them in the base workspace as `epochs_<Name>` (characters not valid in a variable name become `_`). A variable of that name is replaced. Nothing is written to disk. It needs the dataset's Signals output | |

An alert then says what was built: the number of epochs, the event, the window, the signals, the unit count and how many epochs run past the recording.

## The plan

The table lists one row per format and dataset (steps `export:chronux`, `export:fieldtrip`, `export:epochs`), with the output file and a status:

| Status | Meaning |
| --- | --- |
| `ready` | will be written |
| `exists: skip` / `exists: overwrite` | the file exists; **Overwrite** decides |
| `no extract file` | no Signals output yet. Fine when the Signals step runs first in the same run; otherwise run Signals |
| `error: unit identity` | units are requested but the dataset name cannot label them |

This table is refreshed when the tab opens; **Refresh plan** redoes it. **Run this step** runs only the Export step on the ticked datasets.

## What is in the files

**Chronux** (`<Name>_chronux.mat`). Everything is already in the shapes Chronux functions take:

| Variable | Contents |
| --- | --- |
| `LFP`, `MUA`, `SPIKE`, `AUX` | one struct per exported signal: `data` `[nSamples x nChannels]` double (µV; volts for AUX), `params` (Chronux params with `Fs` = the signal's rate), `t`, `labels`, `info` |
| `sp` | sorted units as a `1 x nUnits` struct array with field `times` (seconds), the input of `mtspectrumpt` |
| `spDetected` | threshold detections, one element per channel |
| `units`, `detected` | the source structs |
| `events` | digital lines, `[k x 2]` onset/offset seconds |
| `export` | provenance and time conventions |

**FieldTrip** (`<Name>_fieldtrip.mat`):

| Variable | Contents |
| --- | --- |
| `data_LFP`, `data_MUA`, `data_SPIKE`, `data_AUX` | raw data structures (`ft_datatype_raw`), one trial spanning the recording, with `cfg.event` at that signal's rate |
| `spike` | sorted units (`ft_datatype_spike`): `label` = unit labels, `timestamp` = recording samples |
| `spikeDetected` | detections, one "unit" per channel |
| `event` | events at the recording rate (`type` = line name, `sample`, `duration`) |
| `export` | provenance, including the FieldTrip validation result |

Signals that were not exported are left out of the file. The raw structures and the spike structures share the recording's sample clock through `hdr.TimeStampPerSample`.

**Event epochs** (`<Name>_epochs.mat`), and the `epochs_<Name>` variable of **Epochs to workspace**:

| Variable / field | Contents |
| --- | --- |
| `epochs.event` | where the events came from (line or behavior), the line name, the window, the onsets, offsets and durations, and what was dropped |
| `epochs.trials` | table, one row per epoch: `EpochIndex`, `EpochOnset`, `EpochOffset`, `EpochDuration`, `EpochComplete`, plus `EventIndex` (line source) or `BehaviorRow` and every behavior trial column (behavior source) |
| `epochs.signals` | one struct per signal: `data` `[nTime x nEpochs x nChan]`, `t` (seconds relative to the onset), `fs`, `labels`, `units`, `info` |
| `epochs.units` | one element per sorted unit: `id`, `label`, `class`, `group`, `channel`, `times` (`1 x nEpochs` cell of spike times), `counts` |
| `epochs.detected` | the same per detected channel, or `[]` |
| `epochs.spikes`, `epochs.behavior`, `epochs.meta` | how the spike times are stamped; the session and pairing the events came from; provenance |
| `export` | provenance, the policies applied and the time conventions (file only) |

A spike belongs to an epoch when `onset + tPre < t ≤ onset + tPost`. With **drop the epoch** for either policy, a signal holds fewer epochs than the trial table has rows; its `info.keptTrials` names the rows it kept. The spike epochs always cover every row.

## Using the files

```matlab
C = load("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908_103949_chronux.mat");
[S, f] = mtspectrumc(C.LFP.data(:, 1), C.LFP.params);        % needs Chronux on the path

E = load("D:\EPHYS\SUBJ-ID-1255\SUBJ-ID-1255_260908_103949\SUBJ-ID-1255_260908_103949_epochs.mat").epochs;
lfp = E.signals.LFP.data(:, E.trials.EpochComplete, 1);      % [nTime x nEpochs], channel 1
raster = E.units(3).times;                                    % unit 3's spike times, one cell per epoch
```

Worked examples for each toolbox format (trial-aligned spectra, spike–field coherence, FieldTrip trials) are on [Analysis toolbox exports](Analysis-Toolbox-Exports). Every field is listed in [File formats](File-Formats). For quick-look figures (PSTHs, evoked potentials, tuning) from the same alignment, use the [Analysis app](Analysis-App) instead.
