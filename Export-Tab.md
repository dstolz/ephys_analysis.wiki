<!-- Generated from documentation/EphysPipelineApp.md ("## Export") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Export

An NWB 2 file per dataset, `Export.*` (`Export.Formats` is `nwb`). The inputs
of the analysis toolboxes (Chronux, FieldTrip, kCSD-python, ...) and the data
organized by event are not written here: the [DatasetBrowser](Dataset-Browser)
makes them, with its
[post-processing scripts](Dataset-Browser#the-post-processing-script). The
step reads the Signals step's extract files (`<Name>_extract_<TYPE>.mat`, or
one `<Name>_extract.mat`), so run **Signals** first; units come from the
dataset's [sorted output](Sorting-Tab#sorted-output), which needs a dataset name that
matches the [name pattern](Project-Tab#name-pattern-and-token-columns).

![The Export tab with its formats and its plan](images/app-export-tab.png)

- **NWB 2** (`<Name>.nwb`, [EphysDataset → NWB](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#neurodata-without-borders-nwb))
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
  mua` by default) and digital-input events.
- Output folder and overwrite; **Run this step** runs
  `EphysPipeline.runExport`.
- The targets table lists one row per dataset (step `export:nwb`) with the
  output file and a status: `ready`; `exists: skip` /
  `exists: overwrite` (**Overwrite** decides); `no extract file` (no Signals
  output yet: fine when the Signals step runs first in the same run);
  `error: unit identity` (units are asked for but the dataset name cannot
  label them). It is refreshed when the tab opens; **Refresh plan** redoes
  it.

## What is in the file

Every group and field of `<Name>.nwb` is in [Files on disk](File-Formats#nwb-export-ephysdatasetexportnwb-the-export-step).

For quick-look figures (PSTHs, evoked potentials, tuning) of the same data,
use the [analysis app](Analysis-App).

Worked examples of the toolbox inputs the DatasetBrowser makes (trial-aligned spectra, spike-field coherence, FieldTrip trials) are on [Analysis toolbox exports](Analysis-Toolbox-Exports).
