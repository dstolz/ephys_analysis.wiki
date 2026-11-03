<!-- Generated from documentation/EphysPipelineApp.md ("## Sorting") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Sorting

Kilosort4, or a SpikeInterface sorter, optional (`Sorting.Enabled`). The
step writes `<Name>.bin` with the artifact periods erased (noise by default,
see the Artifacts tab) and runs `run_ks4.py` on it, or, with a
[SpikeInterface sorter](#spikeinterface-sorters) chosen in **Sorter**,
`run_si.py`. See [Running Kilosort4](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#running-kilosort4) and
[Running a SpikeInterface sorter](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#running-a-spikeinterface-sorter).
The tab also associates each dataset with its sorted output and opens it in
phy. Sorting runs in a Python environment of its own
([installation](Installation)); everything else in the pipeline
works without it.

![The Sorting tab](images/app-sorting-tab.png)

<!-- toc -->
**Contents**

- [What a sorting run does](#what-a-sorting-run-does)
- [Settings](#settings)
- [SpikeInterface sorters](#spikeinterface-sorters)
- [Kilosort4 parameters](#kilosort4-parameters)
  - [Parameter details](#parameter-details)
- [Optimize for probe](#optimize-for-probe)
- [Sorted output](#sorted-output)
- [Watching background runs](#watching-background-runs)
- [Dry runs and checking the environment](#dry-runs-and-checking-the-environment)
- [Curating in phy](#curating-in-phy)
- [What phy changed](#what-phy-changed)
- [Things to know](#things-to-know)
- [All Kilosort4 parameters](#all-kilosort4-parameters)

<!-- /toc -->

## What a sorting run does

For each ticked dataset, the Sorting step:

1. works out the artifact periods to erase: the manual periods always, the
   automatic ones when they are on (Artifacts tab). Periods that cover more
   than half of the recording refuse the dataset, because Kilosort4 would
   find no spikes in it and fail;
2. writes the recording to `<output folder>/<Name>.bin` (with its `.json`
   sidecar), or to `<Bin folder>/<Name>.bin` when the **Bin folder** is set,
   with those periods erased and, when the Artifacts tab sets one, the common
   reference subtracted (Kilosort4's own `do_CAR` is then off);
3. writes `settings.json` and a copy of `run_ks4.py` into
   `<output folder>/kilosort4/`, with the probe map Kilosort4 sorts with: a
   copy without the excluded channels' sites (`<probe>_excluded.json`) or with
   the shanks moved apart (`<probe>_spaced.json`, see `shank_spacing` below)
   when needed;
4. starts Python, `"<Python exe>" run_ks4.py settings.json`, or through
   `conda run -n <env>` when **Conda env** is set, in the background or
   blocking (**Execution**).

Kilosort4 writes its phy-format output into `kilosort4/`. Every run writes
`ks4_run.log` and, when it finishes, `ks4_status.json` (`done` or `error`).
A dataset needs a probe (its own, a rule's or the default) and a Python
executable to be sorted.

## Settings

| Control | Maps to |
| --- | --- |
| Enable the Sorting step, Skip datasets already sorted (on by default: a re-sort takes hours and sets the earlier sort's curation aside) | `Sorting.Enabled`, `SkipExisting` |
| Sorter, **Find SpikeInterface sorters** | `Sorting.Sorter`: Kilosort4 (`"kilosort4"`, the default), or a SpikeInterface sorter the button found in the Python env ([SpikeInterface sorters](#spikeinterface-sorters)) |
| Python exe (+ Browse), Conda env | `Sorting.PythonExe`, `CondaEnv` (optional: when set, commands run as `conda run -n <env> "<Python exe>" ...`). A new config starts with the Python exe last set in the app (the `PythonExe` preference), else the `kilosort` conda env's `python.exe` found under `CONDA_EXE` or a `miniconda3`, `anaconda3`, `miniforge3` or `mambaforge` folder in `%LOCALAPPDATA%`, `%USERPROFILE%`, `%ProgramData%` or `C:\` |
| Phy command | preference `PhyCmd`, not part of the config. Blank = the `phy` executable of the `phy` conda env, found in the conda install that holds the Python exe, the one `CONDA_EXE` names, or `%LOCALAPPDATA%\miniconda3`, `%USERPROFILE%\miniconda3` or `%USERPROFILE%\anaconda3`; else `conda run -n phy phy`. phy is started in the sorted-output folder with `pushd` and delayed expansion, so a folder whose path holds `&` or spaces, or a UNC folder, works |
| Execution (background / blocking), Dry run | `Sorting.Execution`, `DryRun`. How many background runs go at once is set on the [Run](Run-and-Flow-Tabs#run) tab |
| Bin folder (+ Browse) | `Sorting.BinDir`: the folder the sorting `.bin` and its `.json` sidecar are written to, as `<Bin folder>/<Name>.bin`. The `.bin` is as large as the recording, so this keeps it out of the per-dataset output folders you copy. Blank (the default) = the dataset's output folder, `<output root>/<Name>`. Only the `.bin` moves: the `kilosort4` folder and every other output stay under the output root. Kilosort4 is given the `.bin`'s full path. Two recordings with the same name would write the same `.bin`, so the plan refuses the second (`error: .bin shared with <key>`) |
| note about artifact periods | read-only: the periods set on the Artifacts tab are erased in the `.bin` Kilosort4 sorts |
| Kilosort4 parameters (five groups, from `EphysPipelineConfig.kilosortParamSpec`), Extra settings (JSON), Kilosort4 parameter docs link | `Sorting.KS4`, `KS4ExtraJSON` ([Kilosort4 parameters](#kilosort4-parameters)) |
| **Optimize for probe** | loads the Kilosort4 parameters saved for the active dataset's probe (else the default probe) from `<probe>.ks4.json` next to the probe map; without that file, offers to generate it from the current parameters or from the probe layout ([details](#optimize-for-probe)) |
| **Reset to defaults** | every `Sorting.KS4` parameter back to its `kilosortParamSpec` default and `KS4ExtraJSON` cleared; the Python and execution settings stay |
| a SpikeInterface sorter's parameters (JSON), their descriptions, **Reset to defaults**, SpikeInterface sorter docs link | in place of the Kilosort4 parameters when a SpikeInterface sorter is chosen: `Sorting.SIParams.<sorter>` ([SpikeInterface sorters](#spikeinterface-sorters)) |
| a Kilosort4 parameter's name (a link) | opens a window of that parameter's definition, function, impact, tuning and defaults ([Parameter details](#parameter-details)) |
| **Sorted output** panel: Dataset, label, **Use folder...**, **Use auto**, **Open in phy** | the active dataset's sorted-output association ([Sorted output](#sorted-output)) |
| **Run this step** | `EphysPipeline.runSorting` over the selected datasets |
| progress label + **<sorter> log** (named for the selected sorter) | background runs (`ks4_run.log` or `si_run.log` tail, `ks4_status.json` or `si_status.json`), see [Watching background runs](#watching-background-runs) |

## SpikeInterface sorters

**Sorter** picks what sorts: Kilosort4, run as it always is (the rest of
this section's Kilosort4 controls), or a sorter that
[SpikeInterface](https://spikeinterface.readthedocs.io) runs. **Find
SpikeInterface sorters** asks the Python exe (and Conda env) which sorters
its SpikeInterface has installed (`EphysDataset.spikeInterfaceSorters`): the
ones that need nothing else, such as `spykingcircus2`, `tridesclous2`,
`lupin` and `simple`, and any other whose package is installed there
(`pip install mountainsort5`, ...). The list is kept in the preference
`SISorters`, so it is there when the app next opens. SpikeInterface's own
`kilosort4` is left out: Kilosort4 runs natively.

With a SpikeInterface sorter chosen, its parameters take the Kilosort4
parameters' place on the tab: a JSON text on the left, seeded with
SpikeInterface's defaults for that sorter, and each parameter's default and
description on the right. What you edit is saved per sorter in
`Sorting.SIParams.<sorter>` (the defaults, or `{}`, are saved as `""`), and
goes over SpikeInterface's defaults when the sorter runs (nested objects key
by key); a name the sorter does not have is dropped, and the run's log says
so. **Reset to defaults** puts the defaults back. Switching the sorter keeps
each sorter's parameters, and Kilosort4's settings stay as they were.

The run (`EphysDataset.runSpikeInterface`, `run_si.py`):

1. the same `.bin` Kilosort4 would sort: the artifact periods erased and the
   common reference applied once. When the `.bin` carries the common
   reference (CAR, CMR or the weighted CAR), the sorter's own is kept out: SpikeInterface's internal sorters
   (`spykingcircus2`, `tridesclous2`, `lupin`) subtract a median reference on
   32 channels or more, which is skipped, and a `do_CAR` / `car` parameter is
   set false, as Kilosort4's `do_CAR` is. The sorter's other preprocessing
   (filtering, whitening, drift correction) is its own;
2. the probe map attached (its `kcoords` are the channel groups), the
   excluded channels' sites left out;
3. templates, amplitudes, spike positions and quality metrics computed on a
   300 Hz high-pass of the `.bin`;
4. each unit labeled `good` or `mua` by the good-unit criteria
   (`Sorting.Quality`, set on the [Review](Review-Tab#review) tab), with
   SpikeInterface's quality metrics and `unitQualityPass`'s rules: these
   sorters give no labels of their own. phy or the Review tab can change
   them as for Kilosort4;
5. phy files written to `<output folder>/si_<sorter>/`, in the layout
   Kilosort4 leaves, so **Open in phy**, the Review tab, the QC report, the
   exports and the analysis read them as they read a Kilosort4 sort.

The sorted output the other tabs read follows the sorter: the
`si_<sorter>` folder when a SpikeInterface sorter is chosen, `kilosort4`
for Kilosort4 (a folder picked with **Use folder...** still wins). Runs of
both kinds share the background slots (**Runs at once** on the Run tab); the
GPUs listed there are Kilosort4's. A dataset with a run of either kind
queued or going is not sorted again, since both sort its `.bin`.
SpikeInterface needs its own install in the Python env (it is in the
`kilosort` env of [INSTALL.md](Installation)).

## Kilosort4 parameters

The parameters are grouped as in Kilosort4's documentation: **Data**,
**Preprocessing**, **Drift correction**, **Spike detection** and
**Clustering & postproc**. Their defaults are a new config's
([All Kilosort4 parameters](#all-kilosort4-parameters)). The control kinds:
int / float / bool fields are sent as typed; a `nullable` field left blank is
left out, so Kilosort4 uses its own default; a `floatinf` field left blank or
`inf` is left out too (Kilosort4's "off"); a `vector` field takes comma- or
space-separated numbers. A field that does not parse keeps the last good
values in the working config, and the status bar says why
([The config model](App-Overview#the-config-model)).

**Extra settings (JSON)** takes any other Kilosort4 setting as a JSON
object, e.g. `{"save_preprocessed_copy": false}`. It is merged last and
overrides the fields. `run_ks4.py` drops, and logs, any setting Kilosort4 does
not accept. One entry is not a Kilosort4 setting: `shank_spacing` (µm, 0 =
off) moves the shanks apart in the probe Kilosort4 sorts with, and only there.
For choosing `whitening_range` and `shank_spacing`, see the
[Kilosort4 notes](Kilosort4-Notes#shank_spacing).

### Parameter details

Each Kilosort4 parameter's name is a link. Clicking it opens a modal
window (**Close** or **Esc** closes it) with the parameter's

- **Definition**: what it is, in which units;
- **Function**: what Kilosort4 does with it;
- **Impact**: what raising or lowering it changes in the sort;
- **Tuning**: when and how to change it, and whether
  [Optimize for probe](#optimize-for-probe) sets it;
- **Default**: this pipeline's (a new config's) and Kilosort4 4.1.7's own.
  Besides `n_chan_bin` and `fs` (filled in from the recording here), they
  differ for `batch_size`, `nblocks`, `Th_universal`, `nearest_templates`,
  `min_template_size` and `x_centers`.

The text was checked against the installed Kilosort4 4.1.7 (its
`parameters.py` and the code that reads each setting) and lives in the app's
private `ks4ParamHelp.m`.

## Optimize for probe

Each probe map keeps its Kilosort4 parameters in a parameter file next to it:
`<probe>.ks4.json` for `<probe>.json`
([format](File-Formats#kilosort4-probe-parameters-probeks4json)).
**Optimize for probe** loads that file with `EphysPipelineConfig.ks4ForProbe`.
The probe is the active dataset's. When that dataset has no probe, or no
project is scanned, it is the config's default probe. The parameters the file
lists are set; every other parameter and the extra settings JSON are left
alone. The dialog lists what changed, with the file's reasons, and warns when
the extra settings JSON sets a loaded parameter (the JSON overrides it). The
log lists every value.

When the probe has no parameter file, an alert says so and offers to generate
`<probe>.ks4.json` with the probe-dependent parameters
(`EphysPipelineConfig.KS4ProbeParams`: `nblocks`, `dmin`, `dminx`,
`nearest_chans`, `nearest_templates`, `min_template_size`, `x_centers`). The
alert lists both sets of values:

| Button | Writes | Then |
| --- | --- | --- |
| **From current parameters** (default) | the Sorting tab's current values | nothing else changes |
| **From probe layout** | the defaults `EphysPipelineConfig.ks4ProbeDefaults` derives from the layout, with their reasons (the button is missing when the probe map has no usable `xc` / `yc`) | the file is loaded, as above |
| **Cancel** | nothing | nothing |

From then on the button loads that file. To change the values, edit the file;
it can also list any other Kilosort4 parameter. The Probe tab's **Probe info**
says whether the selected probe has a parameter file.

The probes in [`pipeline/probes`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/probes/README.md) come with parameter
files holding good defaults, derived from each layout by
`EphysPipelineConfig.ks4ProbeDefaults`. The rules follow Kilosort4's
[parameter guide](https://kilosort.readthedocs.io/en/latest/parameters.html),
and each file's `reasons` says why a value was chosen. To derive defaults for
another probe map `pf`:

```matlab
[v, r] = EphysPipelineConfig.ks4ProbeDefaults(pf);
EphysPipelineConfig.writeKS4Params(pf, v, Description=r.Summary, Reasons=r.Reasons);
```

Shanks are the probe's `kcoords` groups, because Kilosort4 places templates
per `kcoords` value. Every rule starts from the `kilosortParamSpec` default, so
the values depend only on the probe.

| Parameter | Rule |
| --- | --- |
| `nblocks` | `0` (no drift correction) with 64 sites or fewer, or rows 50 µm or more apart; `5` for a single shank spanning 2 mm or more (Neuropixels-like); otherwise `1` (rigid) |
| `dmin` | median spacing of the contact rows within a shank; blank (Kilosort's own estimate) when no shank has two rows |
| `dminx` | median lateral distance to the nearest contact in the same row, when at least half the contacts have one nearby; otherwise to the nearest contact in another column. Single-column shanks keep the default, which has no effect there |
| `nearest_chans` | the default, at most the number of sites |
| `nearest_templates` | the default, at most the number of sites when there are 64 or fewer |
| `min_template_size` | half the median distance to the nearest contact, never below the default |
| `x_centers` | one per shank, or one per 200 µm of a wider shank (2-D arrays) |

`ks4ProbeDefaults` also notes when groups of columns 100 µm or more apart share
one `kcoords` value, which suggests a multi-shank map without per-shank
`kcoords`.

## Sorted output

The **Sorted output** panel shows and changes which sorted-output folder
belongs to the active dataset (`SortingDir`, manifest `sorting`). The Export
step, the Review tab, phy and the analysis read the units from there.

| Control | Effect |
| --- | --- |
| Dataset + label | the active dataset, its association (`auto` or `manual`) and folder, its cluster count, and whether it is phy-curated (`cluster_group.tsv`) or not (`cluster_KSLabel.tsv`) |
| phy lamp + line, **Refresh** | what phy did in that folder ([What phy changed](#what-phy-changed)). **Refresh** reads the folder again, for instance after you save in phy |
| **Use folder...** | pick any folder holding sorted (phy) output (`params.py`), or a folder whose `kilosort4` subfolder holds it. Saved as `manual`, and kept while that folder is not there (a disk not connected): the steps then report it missing, and no other sort stands in for it. The [Review](Review-Tab#review) tab's **Use this sort** does the same for the sort it shows |
| **Use auto** | back to automatic: `kilosort4/` in the dataset's output folder, where the step writes |
| **Open in phy** | opens the associated output in phy with the **Phy command**. Once the sort is curated in phy (the green state of [What phy changed](#what-phy-changed)) the button is green and reads **Open in phy (curated)**, with the save time in its tooltip |

## Watching background runs

Each background run is handed to a MATLAB `timer` (every 3 s) as soon as it
starts: it appends new lines of `ks4_run.log` (`si_run.log`) to the **<sorter> log**, logs
`[done]` / `[error]` when `ks4_status.json` appears (a run whose
process exits without a status file is an error: it leaves `ks4_exit.txt`,
so a missing Python or conda env never looks like a run still going),
rewrites the dataset's manifest, refreshes the Project table rows of the
datasets whose run started or ended (only those) and restates the run's row
on the Run tab. An error in the monitor is logged as
`[error]`, and the monitor restarts itself. The progress label reads *Background
Kilosort4: F of T finished (R running, W waiting to start)*, where *waiting*
counts the datasets the run has not started yet for want of a free slot. How
many runs go at once, the GPUs they share and whether waiting runs are queued
are set on the [Run](Run-and-Flow-Tabs#run) tab. The
timer stops when every tracked run has finished and none is waiting. A re-sort
moves the earlier sort's curation aside first
(`previous_<yyyyMMdd_HHmmss>` in the results folder, see
[launchSorting](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#result--launchsortingresult-wait-device)), and
its result row and log line say where it went. A dataset with a Kilosort4 run
queued or still going is skipped (`skip: Kilosort4 queued` /
`skip: Kilosort4 running` in the plan) and never queued twice.

Closing the app stops the timer but not the Python processes already
running: the next launch follows those runs again, and their
`ks4_status.json` and `ks4_run.log` say how they ended. Queued runs that have
not started can be kept for the next launch or dropped (the app asks first;
see [Run](Run-and-Flow-Tabs#run)). The Run tab's **Stop runs...** ends runs that are going.

A background run cannot feed the Export step's units in the same run: the
units do not exist yet when the step starts, and **Validate config** reports
it as an error. Use **Blocking (wait)** for an all-in-one run, or sort first
and export later.

## Dry runs and checking the environment

With **Dry run** ticked, the step writes `settings.json` and `run_ks4.py`
into `kilosort4/dryrun/` and stops: no `.bin` is written and Python is not
started. Check the settings, the probe and the paths there. The files of a
run already in `kilosort4/`, the record of how its results were made, are not
touched.

## Curating in phy

1. **Open in phy** (here, in the Project tab's **Tools** panel, or on the
   Review tab).
2. Label clusters `good`, `mua` or `noise` in phy and save. phy writes
   `cluster_group.tsv`, whose labels win over Kilosort4's `cluster_KSLabel.tsv`
   wherever units are read. A note per unit is a cluster label named `notes`
   (`cluster_notes.tsv`), which the [Review](Review-Tab#review) tab edits too.
3. Run **Export** again with **Overwrite** so the NWB file carries the curated
   labels. The Review tab and the analysis read them from the sort folder.

## What phy changed

The phy line of the **Sorted output** panel reads the dataset's sort folder
([EphysDataset.phyStatus](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#other-helpers)). Its lamp shows
one of these states:

| Lamp | Line | Read from |
| --- | --- | --- |
| gray | *Not opened in phy.* | no `phy.log` or `.phy/` cache in the folder |
| amber | *Opened in phy, nothing saved* | `phy.log` or `.phy/`, but no file that phy saved |
| amber | *Saved in phy … with no change* | phy saved, but no cluster is labeled and none was merged or split |
| green | *Modified in phy (saved …)*: the labels set in phy (`12 good, 30 mua, 5 noise`), clusters from merges / splits, clusters now | `cluster_info.tsv`, which phy writes on every save and no sorter writes, or phy's `cluster_group.tsv` (header `group`) |

The save time is when `cluster_info.tsv` was last modified, so a copy that
keeps file times (robocopy, the Copy tab) still shows it. phy numbers each
cluster it makes by merging or splitting from the largest id on. The count of
those clusters is therefore the ids in `cluster_info.tsv` beyond the sorter's
(the rows of `templates.npy`). The Project table's **Sorting** column reads
`phy: <n> good units` for the same green state.

## Things to know

- **Channel mapping.** The probe's `chanMap` values are `.bin` rows
  (positions), not hardware channel numbers. They agree when the channel
  numbers have no gaps; when channels were disabled at acquisition, the probe
  map must allow for the gap
  ([Python drivers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#channel-numbering-caveat)).
- **Artifact scan before launch.** With automatic artifact detection on, each
  dataset's scan runs **in MATLAB, synchronously**, before Python is launched,
  even for a background run (and is cached afterwards). Running the
  `artifacts` step first fills the cache.
- **Disk space.** `<Name>.bin` is as large as the recording, and Kilosort4
  leaves its own filtered copy (`temp_wh.dat`). The sorted units need neither;
  the [Clean up](Clean-Up-Tab#clean-up) tab removes them. To keep the `.bin` out of the
  output folders (say, to copy those without it), give the **Bin folder** a
  place of its own, on a scratch disk for example.
- **From a script.** `ds.runKilosort()` writes the `.bin` and runs
  Kilosort4; `Launch=false` writes a run's files and `ds.launchSorting(result)`
  starts it later, on a chosen GPU ([Running Kilosort4](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#running-kilosort4)).

## All Kilosort4 parameters

The parameters of `EphysPipelineConfig.kilosortParamSpec`, with a new
config's defaults and the controls' tooltips. Kind says how the field is
parsed ([Kilosort4 parameters](#kilosort4-parameters)).

| Group | Parameter | Kind | Default | Meaning |
| --- | --- | --- | --- | --- |
| Data | `n_chan_bin` | nullable | blank | Channels in the .bin (blank = auto from data/probe). |
| | `fs` | nullable | blank | Sample rate, Hz (blank = auto from recording). |
| | `tmin` | float | `0` | Start time, s, of data to analyze. |
| | `tmax` | floatinf | `Infinity` | End time, s (Infinity = end of recording). |
| Preprocessing | `highpass_cutoff` | float | `300` | Kilosort4 high-pass cutoff, Hz (Kilosort4 filters internally). |
| | `whitening_range` | int | `32` | Number of nearby channels for whitening. |
| | `shank_spacing` | float | `0` | Extra distance, µm, between neighboring shanks, for sorting only (0 = the probe as it is). Not a Kilosort4 setting: Kilosort4 sorts with a copy of the probe whose shanks are that much further apart |
| | `artifact_threshold` | floatinf | `Infinity` | Zero out any batch with an absolute value at or above this amplitude (Infinity = off). Units are raw ADC counts, not volts: Kilosort4 applies it after its own high-pass filter and CAR, before whitening. For Intan and Open Ephys headstage data 1 count = 0.195 µV, so 5000 is about 1 mV. |
| | `nskip` | int | `25` | Batch stride for computing whitening/drift. |
| | `batch_size` | int | `120000` | Samples per processing batch. |
| | `batch_downsampling` | int | `1` | Downsampling factor across batches for drift. |
| | `nt` | int | `61` | Spike template width, samples. Must be a positive odd integer. |
| | `nt0min` | nullable | blank | Sample index of template peak (blank = auto). |
| | `shift` | nullable | blank | Additive offset applied to data (blank = none). |
| | `scale` | nullable | blank | Multiplicative scale applied to data (blank = none). |
| Drift correction | `nblocks` | int | `0` | Drift-correction blocks (0 = no drift correction). |
| | `binning_depth` | float | `5` | Depth bin size, µm, for drift estimation. |
| | `sig_interp` | float | `20` | Interpolation sigma, µm, for drift correction. |
| | `drift_smoothing` | vector | `0.5, 0.5, 0.5` | Gaussian smoothing [t, x, depth] for drift. |
| | `dmin` | nullable | blank | Vertical channel spacing, µm (blank = auto). |
| | `dminx` | float | `32` | Horizontal channel spacing, µm. |
| Spike detection | `Th_universal` | float | `7` | Threshold for universal (detection) templates. |
| | `Th_learned` | float | `8` | Threshold for learned templates. |
| | `Th_single_ch` | float | `6` | Single-channel detection threshold. |
| | `nearest_chans` | int | `10` | Nearest channels used per template. |
| | `nearest_templates` | int | `58` | Nearest templates considered per spike. |
| | `max_channel_distance` | float | `32` | Max channel distance, µm, for a template. |
| | `max_peels` | int | `100` | Max matching-pursuit iterations per batch. |
| | `templates_from_data` | bool | on | Learn templates from data (vs. fixed bank). |
| | `n_templates` | int | `6` | Number of universal templates. |
| | `n_pcs` | int | `6` | PCs per channel for template features. |
| | `template_sizes` | int | `5` | Number of template spatial scales. |
| | `min_template_size` | float | `15` | Smallest template spatial scale, µm. |
| Clustering & postproc | `acg_threshold` | float | `0.2` | Refractory ACG threshold for splits. |
| | `ccg_threshold` | float | `0.25` | CCG threshold for merges. |
| | `cluster_neighbors` | int | `10` | Neighbors used during clustering. |
| | `cluster_downsampling` | int | `20` | Spike downsampling for clustering. |
| | `max_cluster_subset` | int | `25000` | Max spikes used per clustering pass. |
| | `x_centers` | int | `4` | Number of horizontal cluster centers. |
| | `cluster_init_seed` | int | `5` | RNG seed for cluster initialization. |
| | `duplicate_spike_ms` | float | `0.25` | Window, ms, for removing duplicate spikes. |
| | `position_limit` | float | `100` | Max distance, µm, for spike position estimate. |
