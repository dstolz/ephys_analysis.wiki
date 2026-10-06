<!-- Generated from documentation/EphysPipelineApp.md ("## Export") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Export

Files for external toolboxes, and the same data organized by event,
`Export.*`: one file per format ticked (`Export.Formats`). Nothing about
spectra, tapers or Chronux functions appears here: the app only writes files,
and no toolbox is needed to write them. The exports are independent: none is
built from another. They read the Signals step's extract files
(`<Name>_extract_<TYPE>.mat`, or one `<Name>_extract.mat`), so run **Signals**
first; detected spikes come from the Spikes step's file, and units from the
dataset's [sorted output](Sorting-Tab#sorted-output), which need a dataset name that
matches the [name pattern](Project-Tab#name-pattern-and-token-columns).

![The Export tab with its formats and its plan](images/app-export-tab.png)

- **Chronux** (`<Name>_chronux.mat`, [format](File-Formats#chronux-export-ephysdatasetexportchronux-the-export-step)),
  **FieldTrip** (`<Name>_fieldtrip.mat`,
  [FieldTripExport](https://github.com/dstolz/ephys_analysis/blob/main/documentation/FieldTripExport.md)), **Event epochs**
  (`<Name>_epochs.mat`, the same data organized by event —
  [`EphysDataset.eventEpochs`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#event-organized-epoched-data))
  and **kCSD-python** (`<Name>_kcsd.npz`, the LFP in mV and its channels'
  probe positions in mm as `ele_pos` / `pots` for kCSD-python's `KCSD1D` /
  `KCSD2D`, [format](File-Formats#kcsd-export-ephysdatasetexportkcsd-the-export-step)).
  kCSD needs a probe (the dataset's own, a rule's or the default) and leaves
  out the interpolated bad channels; units and detected spikes are not part
  of it. **NWB 2** (`<Name>.nwb`, [EphysDataset → NWB](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#neurodata-without-borders-nwb))
  holds the electrodes on the probe, the signals, the sorted units with
  their quality metrics, the paired trials, the digital lines and the erased
  periods. It is written by Python (pynwb) and checked with nwbinspector.
- **NWB** (`Export.NWB`): the electrode location; the subject's species,
  sex and age; the time zone the recording was made in; experimenter, lab
  and institution; the Python and conda env (blank = the Sorting tab's); and
  **Check with nwbinspector**. Anything left blank is not written, and
  nwbinspector reports a subject without species, sex or age.
- What to include: signals (`Export.Signals`, e.g. `LFP, MUA`; blank = every
  signal in the extract: LFP, MUA, SPIKE, AUX), sorted units (+ groups, `good,
  mua` by default), detected spikes (from the Spikes step's file), digital-input
  events; **Validate with FieldTrip** (FieldTrip's own `ft_datatype_*` checks)
  when it is on the path. These choices apply to every format, the epoch file
  included.
- **Event epochs**: where the onsets come from (`Export.EpochSource`: the
  pulses of a digital-input line, or the trials paired on the
  [Trials](Trials-Tab#trials) tab, which bring their session columns with them; a
  pairing that is not approved gives a warning), the line (blank = the trial
  line, else the only line), the window around each onset (default −0.2 to
  0.5 s), what to do with a window that runs past the recording (*pad with
  NaN*, the default, which flags the row `EpochComplete = false`; *drop the
  epoch*; *error*) or holds `NaN` / `Inf` samples (*keep the epoch*, the
  default; *drop*; *error*), what to do with an epoch that
  touches an artifact period the Signals step erased (**Artifact periods:**
  *touching one: drop the epoch*, the default, leaves it out of the signals as
  the analysis does; *touching one: keep it (flagged)*; the trials table flags
  it either way, `Export.EpochArtifacts`), how the per-epoch spike
  times are stamped (*0 at the onset*, the default; *0 at the window start*;
  *recording clock*), the class of the epoched samples (*double*, the
  default; *single*; *as recorded*: the values never change) and the onset
  rule (*event*, the default, for digital-input times `t = row / origFs`:
  `round((t − 1/origFs) × Fs) + 1`, the signal row nearest the event's
  recording row, which at the recording rate is that row, `round(t × Fs)`;
  *sample*: `round(t × Fs) + 1`, for times on a continuous time base).
  Nothing is averaged, smoothed or resampled.
  **Epochs to workspace** builds that struct for the active dataset with
  these settings and puts it in the base workspace as `epochs_<name>`
  (replacing a variable of that name); an alert says what was built. Nothing
  is written to disk. It needs the dataset's Signals output.
- Output folder, overwrite, MAT version; **Run this step** runs
  `EphysPipeline.runExport`.
- The targets table lists one row per format and dataset (steps
  `export:chronux`, `export:fieldtrip`, `export:epochs`, `export:kcsd`,
  `export:nwb`) with the output file and a status: `ready`; `exists: skip` /
  `exists: overwrite` (**Overwrite** decides); `no extract file` (no Signals
  output yet: fine when the Signals step runs first in the same run);
  `error: unit identity` (units are asked for but the dataset name cannot
  label them). It is refreshed when the tab opens; **Refresh plan** redoes
  it.

## What is in the files

Every variable and field is in [Files on disk](File-Formats):

- `<Name>_chronux.mat`: one struct per signal (`data`
  `[nSamples x nChannels]`, Chronux `params` with the signal's `Fs`, `t`,
  `labels`, `info`), the sorted units as `sp` (a struct array with `times`, the input
  of `mtspectrumpt`), the detections as `spDetected`, the events, and
  `export` (provenance and time conventions)
  ([format](File-Formats#chronux-export-ephysdatasetexportchronux-the-export-step)).
- `<Name>_fieldtrip.mat`: `data_<SIG>` raw structures (`ft_datatype_raw`),
  `spike` / `spikeDetected` (`ft_datatype_spike`), `event`, and `export` with
  the validation result ([format](File-Formats#fieldtrip-export-ephysdatasetexportfieldtrip-the-export-step)).
- `<Name>_epochs.mat`: `epochs` with the event, a trials table (one row per
  epoch), the signals as `[nTime x nEpochs x nChan]`, the units' and
  detections' spike times per epoch, and `export`
  ([format](File-Formats#epoch-export-ephysdatasetexportepochs-the-export-step)).
- `<Name>_kcsd.npz` and `<Name>.nwb`: see their formats above.

For quick-look figures (PSTHs, evoked potentials, tuning) of the same data,
use the [analysis app](Analysis-App).

Worked examples of the toolbox formats (trial-aligned spectra, spike-field coherence, FieldTrip trials) are on [Analysis toolbox exports](Analysis-Toolbox-Exports).
