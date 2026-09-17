The **Sorting** tab configures spike sorting with **Kilosort4** run through **SpikeInterface**, associates each dataset with its sorted output, and opens sorted output in **phy**. Sorting runs in a separate Python environment ([Installation](Installation), steps 3–6). Everything else in the pipeline works without it.

![Sorting tab](images/app-sorting-tab.png)

## What a sorting run does

For each ticked dataset, the Sorting step:

1. works out the artifact periods to silence: manual periods always, automatic ones when enabled on the [Artifacts tab](Artifacts-Tab);
2. writes `si_config.json` and a copy of the driver script `run_si_ks4.py` into `<output folder>/kilosort4/`;
3. starts Python with `"<Python exe>" run_si_ks4.py si_config.json`, or through `conda run -n <env>` when **Conda env** is set.

The driver then:

- reads the raw recording with SpikeInterface (no intermediate `.bin` file) and attaches the probe map;
- removes or interpolates the excluded and automatically detected bad channels;
- applies the optional SpikeInterface preprocessing and zeroes the artifact periods;
- runs Kilosort4.

The results go to `kilosort4/si/`, with the phy-format output in `kilosort4/si/sorter_output/`. Each run wipes `kilosort4/si/` first. Every run writes `ks4_run.log` and, when it finishes, `ks4_status.json` (`done` or `error`).

A dataset needs a probe map ([Probe tab](Probe-Tab)) and a Python executable before it can be sorted.

## Settings

| Control | Meaning | Config field |
| --- | --- | --- |
| **Enable the Sorting step (SpikeInterface + Kilosort4)** | include sorting in pipeline runs | `Sorting.Enabled` |
| **Skip datasets already sorted** | leave datasets that already have sorted output alone | `Sorting.SkipExisting` |
| **Python exe** + **...** | `python.exe` of the environment with SpikeInterface and Kilosort4 | `Sorting.PythonExe` |
| **Conda env** | optional; when set, commands run as `conda run -n <env> "<Python exe>" ...` | `Sorting.CondaEnv` |
| **Execution** | **Non-blocking (background)**: launch and return, then watch progress in the log. **Blocking (wait)**: MATLAB waits for each dataset to finish | `Sorting.Execution` |
| **Phy command** | how to start phy; blank = `conda run -n phy phy`. An app preference, not part of the config | |
| **Dry run (write si_config.json + driver only)** | write the config and driver without starting Python | `Sorting.DryRun` |

### SpikeInterface preprocessing

Kilosort4 still high-passes and whitens the data itself, so this preprocessing is optional.

| Control | Meaning | Default |
| --- | --- | --- |
| **Detect bad channels (auto)** | run SpikeInterface `detect_bad_channels` | on |
| **Detector method** | `coherence+psd`, `std`, `mad` or `neighborhood_r2` | `coherence+psd` |
| **Action** | `remove` or `interpolate` the bad channels | `remove` |
| **Common reference (CMR/CAR)** + **Operator** | global common reference, `median` or `average`. When on, Kilosort4's own CAR is switched off (`do_CAR = false`) | off, median |
| **Bandpass filter in SpikeInterface (off = let KS4 filter)** + **Filter min / max (Hz)** | band-pass before sorting | off, 300–6000 Hz |

**Excluded channels** from the [Probe tab](Probe-Tab#excluding-channels) are added to the automatically detected bad channels. Both then follow **Action**: with `interpolate`, your excluded channels are interpolated rather than removed. If the list covers every channel, nothing is removed and the log says so. Bad channels are detected on the band-passed recording when the SpikeInterface filter is on, otherwise on a 300 Hz high-passed copy.

## Kilosort4 parameters

The parameters are grouped as in Kilosort4's documentation: **Data**, **Preprocessing**, **Drift correction**, **Spike detection** and **Clustering & postproc**. Field types:

- **number and checkbox fields** are sent as typed;
- a **blank** field (*blank = auto/none*) is left out, so Kilosort4 uses its own default;
- **Infinity** (*Infinity = off*) is left out too, which is Kilosort4's "off";
- **vector** fields (`drift_smoothing`) take comma- or space-separated numbers.

**Extra settings (JSON)** takes any other Kilosort4 setting as a JSON object, e.g. `{"save_preprocessed_copy": false}`. It is merged last and overrides the fields above. Settings that SpikeInterface's Kilosort4 wrapper does not accept are dropped and logged by the driver. `tmin` / `tmax` crop the recording before sorting.

> A text field that cannot be parsed, such as a letter in a number field, silently falls back to its default. Check the values after typing. **Optimize for probe** reports parse errors.

| Button | Effect |
| --- | --- |
| **Optimize for probe** | load the parameters saved for the probe (below) |
| **Reset to defaults** | every Kilosort4 parameter back to its default, and **Extra settings (JSON)** cleared. Python, execution and SpikeInterface settings stay |

The defaults are listed at the end of this page, in [All Kilosort4 parameters](#all-kilosort4-parameters).

### Optimize for probe

Good Kilosort4 values depend on the probe layout: drift blocks, contact spacing, how many neighbouring channels to use. Each probe map can keep its parameters next to it, as `<probe>.ks4.json` beside `<probe>.json`. **Optimize for probe** loads that file for the active dataset's probe (or the config's default probe when the dataset has none). It sets the parameters the file lists and leaves the others alone. A dialog lists what changed with the file's reason for each value, and warns when **Extra settings (JSON)** overrides one of them.

When the probe has no parameter file, the app offers to create one:

| Button | Writes | Then |
| --- | --- | --- |
| **From current parameters** | the tab's current values of the probe-dependent parameters | nothing else changes |
| **From probe layout** | values derived from the layout, each with a reason (not offered when the map has no usable positions) | the file is loaded |
| **Cancel** | nothing | |

The probe-dependent parameters are `nblocks`, `dmin`, `dminx`, `nearest_chans`, `nearest_templates`, `min_template_size` and `x_centers`. The layout rules follow Kilosort4's [parameter guide](https://kilosort.readthedocs.io/en/latest/parameters.html):

| Parameter | Derived from the layout |
| --- | --- |
| `nblocks` | `0` (no drift correction) with 64 sites or fewer, or rows 50 µm or more apart; `5` for a single shank spanning 2 mm or more; otherwise `1` (rigid) |
| `dmin` | median spacing of contact rows within a shank; blank (Kilosort4 estimates it) when no shank has two rows |
| `dminx` | median lateral distance to the nearest contact in the same row, when at least half the contacts have one; otherwise to the nearest contact in another column |
| `nearest_chans` | the default, at most the number of sites |
| `nearest_templates` | the default, at most the number of sites when there are 64 or fewer |
| `min_template_size` | half the median distance to the nearest contact, never below the default |
| `x_centers` | one per shank, or one per 200 µm of a wider shank |

The probe maps in `pipeline/probes` already have parameter files. Edit a `.ks4.json` to tune a probe; it may list any other Kilosort4 parameter too. The **Probe info** panel on the Probe tab says whether a probe has one.

## Sorted output

The **Sorted output** panel shows and changes which sorted-output folder belongs to the active dataset. That association is saved in its manifest and used by the Spikes and Export steps and the Review tab.

| Control | Effect |
| --- | --- |
| **Dataset** + status text | the active dataset, its association (`auto` or `manual`), the folder, the cluster count and whether it is curated (phy's `cluster_group.tsv` exists) |
| **Use folder...** | pick any folder that holds Kilosort4 / phy output (`params.py`). Saved as `manual` and restored on the next scan while `params.py` is still there |
| **Use auto** | go back to automatic discovery: the first of `kilosort4/si/sorter_output`, `kilosort4/sorter_output`, `kilosort4` that has `params.py` |
| **Open in phy** | open the associated output in phy with the **Phy command** |
| **Run this step** | run the Sorting step on the ticked datasets (switches to the Run tab) |

## Watching background runs

With **Non-blocking (background)**, each launched run is watched by a timer that checks every 3 seconds:

- new lines of `ks4_run.log` appear in **Kilosort4 log (background runs stream here)**;
- the progress text reads `Background Kilosort4: N/M complete (K running).`;
- when `ks4_status.json` appears, the run is logged as `[done]` or `[error]`, the dataset's manifest is rewritten and the Project table is refreshed.

Closing the app stops the watching but **not** the Python processes. Their `ks4_status.json` and `ks4_run.log` tell you how they ended.

A background run cannot feed the Spikes step (sorted units) or the Export step (units) **in the same run**: the units don't exist yet when those steps start. **Validate config** reports this as an error. Use **Blocking (wait)** for an all-in-one run, or sort first and run Spikes and Export later.

## Dry runs and checking the environment

With **Dry run** ticked, the step writes `si_config.json` and `run_si_ks4.py` and stops. Run the driver in check mode in a terminal. It loads the recording, attaches the probe and builds the preprocessing chain without sorting, then prints `CHECK OK: ...`:

```bat
"<Python exe>" "<output folder>\kilosort4\run_si_ks4.py" "<output folder>\kilosort4\si_config.json" --check
```

## Curating in phy

1. **Open in phy** (here, on the Project tab, or on the Review tab).
2. Label clusters `good`, `mua` or `noise` in phy and save. phy writes `cluster_group.tsv`, whose labels take precedence over Kilosort4's `cluster_KSLabel.tsv` everywhere units are read. To keep a note per unit, add a cluster label named `notes`; the [Review tab](Review-Tab) edits the same `cluster_notes.tsv`.
3. Rerun **Spikes** and **Export** with **Overwrite** on to pick up the curated labels.

## Things to know

- **Channel mapping.** The SpikeInterface engine matches each probe `chanMap` entry to the recording channel whose ID **ends in that number** (`A-016` → 16). This agrees with channel positions when channel numbers have no gaps. It can go wrong when channels were disabled at acquisition, or when a recording spans two ports (`A-000` and `B-000` both end in 0). See [Python drivers](Python-Drivers).
- **Artifact scan before launch.** With automatic artifact detection on and no cached intervals, the recording is scanned in MATLAB before Python starts, even for a background run. Running the `artifacts` step first fills the cache.
- **`.bin` engine.** Scripts can also write a Kilosort4 `.bin` and sort that (`toBin` + `runKilosort`); see [Working with datasets](Working-with-Datasets#spike-sorting-from-a-script).

## All Kilosort4 parameters

The defaults below are what a new config holds. `kind` shows how the field is parsed: `nullable` blank = Kilosort4's default, `floatinf` Infinity = off.

#### Data

| Parameter | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `n_chan_bin` | nullable | *(blank = Kilosort4 default)* | Channels in the .bin (blank = auto from data/probe). |
| `fs` | nullable | *(blank = Kilosort4 default)* | Sample rate, Hz (blank = auto from recording). |
| `tmin` | float | `0` | Start time, s, of data to analyze. |
| `tmax` | floatinf | `Infinity` | End time, s (Infinity = end of recording). |

#### Preprocessing

| Parameter | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `highpass_cutoff` | float | `300` | KS4 high-pass cutoff, Hz (KS4 filters internally). |
| `whitening_range` | int | `32` | Number of nearby channels for whitening. |
| `artifact_threshold` | floatinf | `Infinity` | Zero out any batch with an absolute value at or above this amplitude (Infinity = off). Units are raw ADC counts, not volts: KS4 applies it after its own high-pass filter and CAR, before whitening. For Intan data 1 count = 0.195 uV, so 5000 is about 1 mV. |
| `nskip` | int | `25` | Batch stride for computing whitening/drift. |
| `batch_size` | int | `120000` | Samples per processing batch. |
| `batch_downsampling` | int | `1` | Downsampling factor across batches for drift. |
| `nt` | int | `61` | Spike template width, samples. |
| `nt0min` | nullable | *(blank = Kilosort4 default)* | Sample index of template peak (blank = auto). |
| `shift` | nullable | *(blank = Kilosort4 default)* | Additive offset applied to data (blank = none). |
| `scale` | nullable | *(blank = Kilosort4 default)* | Multiplicative scale applied to data (blank = none). |

#### Drift correction

| Parameter | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `nblocks` | int | `0` | Drift-correction blocks (0 = no drift correction). |
| `binning_depth` | float | `5` | Depth bin size, um, for drift estimation. |
| `sig_interp` | float | `20` | Interpolation sigma, um, for drift correction. |
| `drift_smoothing` | vector | `0.5, 0.5, 0.5` | Gaussian smoothing [t, x, depth] for drift. |
| `dmin` | nullable | *(blank = Kilosort4 default)* | Vertical channel spacing, um (blank = auto). |
| `dminx` | float | `32` | Horizontal channel spacing, um. |

#### Spike detection

| Parameter | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `Th_universal` | float | `7` | Threshold for universal (detection) templates. |
| `Th_learned` | float | `8` | Threshold for learned templates. |
| `Th_single_ch` | float | `6` | Single-channel detection threshold. |
| `nearest_chans` | int | `10` | Nearest channels used per template. |
| `nearest_templates` | int | `58` | Nearest templates considered per spike. |
| `max_channel_distance` | float | `32` | Max channel distance, um, for a template. |
| `max_peels` | int | `100` | Max matching-pursuit iterations per batch. |
| `templates_from_data` | bool | true | Learn templates from data (vs. fixed bank). |
| `n_templates` | int | `6` | Number of universal templates. |
| `n_pcs` | int | `6` | PCs per channel for template features. |
| `template_sizes` | int | `5` | Number of template spatial scales. |
| `min_template_size` | float | `15` | Smallest template spatial scale, um. |

#### Clustering & postproc

| Parameter | Kind | Default | Meaning |
| --- | --- | --- | --- |
| `acg_threshold` | float | `0.2` | Refractory ACG threshold for splits. |
| `ccg_threshold` | float | `0.25` | CCG threshold for merges. |
| `cluster_neighbors` | int | `10` | Neighbors used during clustering. |
| `cluster_downsampling` | int | `20` | Spike downsampling for clustering. |
| `max_cluster_subset` | int | `25000` | Max spikes used per clustering pass. |
| `x_centers` | int | `4` | Number of horizontal cluster centers. |
| `cluster_init_seed` | int | `5` | RNG seed for cluster initialization. |
| `duplicate_spike_ms` | float | `0.25` | Window, ms, for removing duplicate spikes. |
| `position_limit` | float | `100` | Max distance, um, for spike position estimate. |
