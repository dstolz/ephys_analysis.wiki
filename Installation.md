This page sets up a Windows 11 machine to run `EphysPreprocessingApp` end to end. Everything except spike sorting and the probe designer needs MATLAB alone, so you can start preprocessing (signals, spike detection, exports) before Python is installed.

## What you need

| Component | Purpose | Required? |
| --- | --- | --- |
| MATLAB R2023a or later, with the **Signal Processing Toolbox** | Runs the app and every MATLAB step | Yes |
| This repository | The pipeline code | Yes |
| Parallel Computing Toolbox | Runs artifact and spike-detection chunks on a process pool | Optional |
| Statistics and Machine Learning Toolbox | `zscore`, for automatic bad-channel detection in derived signals | Optional |
| Image Processing Toolbox | `bwlabel` for digital events (there is a fallback) | Optional |
| Miniconda (Windows) | Hosts the Python environments below | For sorting / probe design |
| `kilosort` conda env: spikeinterface, kilosort, probeinterface, neo, torch | The Sorting step (either engine) and the probe designer | For sorting / probe design |
| `h5py` in the `kilosort` env | Sorting Open Ephys NWB sessions with the SpikeInterface engine | Only for that |
| NVIDIA GPU and driver | Kilosort4 is much faster on a GPU | Recommended |
| `phy` conda env | Manual curation of sorting results | Optional |
| [FieldTrip](https://www.fieldtriptoolbox.org/) | Validating and analyzing the FieldTrip export | Optional |
| [Chronux](http://chronux.org) (bundled in `toolboxes/chronux`) | Analyzing the Chronux export | Optional |

## 1. Install MATLAB

1. Install MATLAB **R2023a or later**. The Visualize tab uses `xregion` (R2023a), and the code relies on `arguments` blocks and string arrays. The code is developed and tested on R2025a.
2. Include the **Signal Processing Toolbox**. Filtering, resampling and derived signals call `butter`, `filtfilt` and `resample` directly.

## 2. Put the repository on the MATLAB path

1. Clone the repository (or download and unzip it), for example to `C:\src\ephys_analysis`:
   ```bat
   git clone https://github.com/dstolz/ephys_analysis.git C:\src\ephys_analysis
   ```
2. In MATLAB:
   ```matlab
   addpath_nogit('C:\src\ephys_analysis')
   ```
   This adds the repository and every subfolder (`pipeline/`, `analysis/` for the analysis app, `vendor/` and the bundled `toolboxes/chronux`) and skips `.git` folders. Run `savepath` if you want it to persist, or run the line at the start of each session (for example in `startup.m`).

   > **Shadowed functions.** The bundled Chronux brings its own `findpeaks`, and its `locfit` add-on brings `predict`, `residuals` and `aic`. With the whole repository on the path, these come before the MATLAB toolbox functions of the same name. The pipeline calls none of them. If your own code needs the Signal Processing Toolbox `findpeaks`, remove Chronux from the path in that session: `rmpath(genpath('C:\src\ephys_analysis\toolboxes\chronux'))`.

## 3. (Recommended) NVIDIA GPU

Kilosort4 runs on CPU, but slowly for anything beyond a test. With an NVIDIA GPU, install the current driver from [nvidia.com/drivers](https://www.nvidia.com/Download/index.aspx). You do **not** need the CUDA Toolkit, because the PyTorch wheel in step 4 bundles its own CUDA runtime.

## 4. Miniconda and the `kilosort` environment

1. Install [Miniconda for Windows](https://docs.conda.io/en/latest/miniconda.html) (64-bit). The default location is fine. When a new config is created, the app looks for `envs\kilosort\python.exe` under `%LOCALAPPDATA%\miniconda3`, `%USERPROFILE%\miniconda3` and `%USERPROFILE%\anaconda3`.
2. Open **Anaconda Prompt (miniconda3)** and create the environment (the known-good environment uses Python 3.11):
   ```bat
   conda create -n kilosort python=3.11 -y
   conda activate kilosort
   ```
3. Install the sorting stack (known-good versions):
   ```bat
   pip install spikeinterface[full]==0.104.5 kilosort==4.1.7 probeinterface==0.3.2 neo==0.14.4
   ```
4. Install PyTorch:
   - with an NVIDIA GPU (CUDA 11.8):
     ```bat
     pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cu118
     ```
   - CPU only:
     ```bat
     pip install torch==2.7.1
     ```
5. Check the environment:
   ```bat
   python -c "import spikeinterface, kilosort, probeinterface, torch; print(torch.cuda.is_available())"
   ```
   It prints `True` with a working GPU build and `False` (no error) on CPU. On a machine with more than one GPU, `python -c "import torch; print(torch.cuda.device_count())"` gives the count; list them in the Run tab's **GPUs** box (`cuda:0, cuda:1`) so that Kilosort4 runs going at once each get their own.
6. Optional, for Open Ephys sessions recorded in the **NWB** format and sorted with the SpikeInterface engine (the default):
   ```bat
   conda install -n kilosort h5py
   ```
   Open Ephys Binary and Open Ephys format sessions need nothing extra, and the native Kilosort4 engine reads NWB files in MATLAB.

Conda does **not** need to be on the Windows `PATH`: the app calls the environment's `python.exe` by its full path.

## 5. (Optional) `phy` for manual curation

phy's dependencies conflict with the `kilosort` environment, so it gets its own:

```bat
conda create -n phy python=3.11 -y
conda activate phy
pip install phy --pre --upgrade
```

Skip this if you won't curate by hand. Kilosort4 writes phy-format output either way.

## 6. Point the app at Python

1. Start the app:
   ```matlab
   EphysPreprocessingApp
   ```
2. On the [Sorting tab](Sorting-Tab):
   - **Python exe**: a new config is filled in with `...\miniconda3\envs\kilosort\python.exe` when that file exists in a standard location. Otherwise browse to it with **...**. The path is part of the pipeline config (`Sorting.PythonExe`), so save the config (**File → Save config**).
   - **Conda env**: leave blank. The Python exe already points inside the environment. When set, commands run through `conda run -n <env>`.
   - **Engine**: leave **SpikeInterface + Kilosort4** unless you want Kilosort4 to sort a `.bin` copy of the recording natively ([Sorting tab](Sorting-Tab#what-a-sorting-run-does)). Both use the same environment.
   - **Phy command**: leave blank for the default: the `phy` executable of the `phy` environment from step 5, found next to the Python exe's conda install (also through `CONDA_EXE` or the usual per-user install folders), else `conda run -n phy phy` (which needs `conda` on `PATH`). Use `phy` if phy is on `PATH`, or `conda run -n <name> phy` for another environment name. This is an app preference, not part of the config.

## 7. Verify

Run the MATLAB test suites. They need no Python and no real data:

```matlab
cd C:\src\ephys_analysis\pipeline
run_all_tests
```

Then check the sorting environment against a recording without sorting anything:

1. On the Sorting tab, with the SpikeInterface engine, tick **Dry run**. **Run this step** then writes `si_config.json` and a copy of `run_si_ks4.py` into `<output folder>\kilosort4\` without launching Python.
2. In a terminal, run the driver in check mode:
   ```bat
   "<PythonExe>" "<output folder>\kilosort4\run_si_ks4.py" "<output folder>\kilosort4\si_config.json" --check
   ```
   It loads the recording, attaches the probe and builds the preprocessing chain, then prints `CHECK OK: ...`. This is the quickest way to confirm the environment and a recording format are compatible.

No recordings yet? **File → Create synthetic test project...** writes a complete project to try everything on. See [Quick start](Quick-Start).

## Troubleshooting installation

| Symptom | Fix |
| --- | --- |
| "No python executable configured" | Set **Python exe** on the Sorting tab (`Sorting.PythonExe`), or `ds.PythonExe` when scripting `EphysDataset` |
| `neo` / `read_intan` complains about a missing `.dat` file | Split-format Intan recordings need every declared stream's `.dat` file (e.g. `digitalin.dat`), even streams you don't use |
| `torch.cuda.is_available()` is `False` on a GPU machine | The CPU wheel was installed. Reinstall with the CUDA index URL (step 4) and check the NVIDIA driver |
| phy does not open | Check that `params.py` exists in the sorted-output folder and that **Phy command** matches how phy was installed |
| `Undefined function 'xregion'` on the Visualize tab | MATLAB is older than R2023a |
| `butter` / `filtfilt` not found | The Signal Processing Toolbox is missing |

More problems and their fixes: [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
