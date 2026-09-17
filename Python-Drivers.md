Three Python scripts do the work MATLAB cannot: spike sorting through SpikeInterface, sorting a `.bin` with Kilosort4, and building probe maps with probeinterface. MATLAB never imports Python (`pyenv` is not used): it calls an executable with `system()`.

```text
"<PythonExe>" "<script>" <args...>
conda run -n <CondaEnv> "<PythonExe>" "<script>" <args...>      % when Conda env is set
```

| Script | Called by | Needs |
| --- | --- | --- |
| [`run_si_ks4.py`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysDataset/run_si_ks4.py) | `EphysDataset.runSpikeInterface` (the pipeline's Sorting step) | spikeinterface, probeinterface, neo, kilosort, torch |
| [`run_ks4.py`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysDataset/run_ks4.py) | `EphysDataset.runKilosort` (the `.bin` engine) | kilosort, torch |
| [`probe_tool.py`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/%40EphysPreprocessingApp/probe_tool.py) | `EphysPreprocessingApp.runProbeTool`, used by the probe designer | probeinterface |

The two sorting drivers are **copied into each run folder** before they run, so every run keeps the exact script it used. Known-good versions (see [Installation](Installation)): Python 3.11, spikeinterface 0.104.5, kilosort 4.1.7, probeinterface 0.3.2, neo 0.14.4, torch 2.7.1 (CUDA 11.8).

## `run_si_ks4.py`

```bat
run_si_ks4.py <si_config.json> [--check]
```

The config is written by `runSpikeInterface`; its schema is in [File formats](File-Formats#si_configjson).

### Building the recording

1. **Load**, dispatching on `recording.reader`, which comes from the dataset reader's `siRecordingSpec()`:
   - `intan`, split layouts: `info.rhd` through `read_intan`, using the stream whose name contains `amplifier`;
   - `intan`, traditional: every listed `.rhd` that exists, concatenated in the given (chronological) order;
   - `binary`: the flat channel-major file through `read_binary`, using the descriptor's `dtype`, `n_chan`, `fs`, `gain_to_uV` and `offset`.

   Any other value raises an error, so a new reader either returns a binary-shaped spec or gets a branch here.
2. **Unsigned to signed**, when the dtype is unsigned: Kilosort4 refuses unsigned input.
3. **Crop**: `tmin` / `tmax` are removed from the Kilosort4 settings and applied as a frame slice, because the SpikeInterface wrapper does not accept them.
4. **Manual exclusions**: `exclude_channels` (0-based positions) are mapped to channel IDs **before** the probe is attached.
5. **Attach the probe**: `xc`, `yc`, `chanMap` and `kcoords` from the probe `.json` become circular contacts of radius 6 µm. Each `chanMap` value is matched to the recording channel whose ID **ends in that integer** (`A-016` → 16). Probe sites whose number is not in the recording are dropped and logged ("disabled at acquisition?").
6. **Band-pass**, when `preprocessing.filter.enabled`.
7. **Bad channels**: `detect_bad_channels(method)` runs on the band-passed recording when there is one, otherwise on a 300 Hz high-passed copy. Its detections are **unioned** with the manual exclusions, and the union is removed or interpolated per `action`. If the union covers every channel, nothing is removed and a warning is logged.
8. **Common reference**, when enabled, with the chosen operator. MATLAB then also sets Kilosort4's `do_CAR = false`, so the data is not re-referenced twice.
9. **Silence artifacts**, when `silence_periods.enabled`: each `[t0 t1]` is shifted by `−tmin`, converted with `round(t·fs)`, clamped to the recording, and periods that end where they start are dropped. The rest are zeroed.

### Sorting

- Only the `ks4` keys that `get_default_sorter_params('kilosort4')` accepts are passed on. The rest are dropped and logged.
- `delete_recording_dat` defaults to `False`, so the preprocessed `recording.dat` stays for phy.
- `run_sorter('kilosort4', rec, folder=<kilosort4>/si, remove_existing_folder=True, verbose=True, **params)`. **`<kilosort4>/si` is wiped on every run**; MATLAB's bookkeeping files live one level up and survive.

### Status and checking

| Outcome | `ks4_status.json` | Log line |
| --- | --- | --- |
| success | `{"state": "done", "num_units": N, "bad_channels": [...], "dropped_params": [...]}` | `KILOSORT4_DONE units=N` |
| failure | `{"state": "error", "message": "...", "traceback": "..."}` | `KILOSORT4_ERROR` |

`--check` builds the recording and the parameter list, prints `CHECK OK: ...` and stops. It writes no status file. This is the fastest way to prove an environment and a recording work together:

```bat
"<PythonExe>" "<output folder>\kilosort4\run_si_ks4.py" "<output folder>\kilosort4\si_config.json" --check
```

Get those two files without sorting by ticking **Dry run** on the [Sorting tab](Sorting-Tab), or `ds.runSpikeInterface(DryRun=true)`.

### Channel-numbering caveat

`chanMap` values are matched to channel IDs by their **trailing integer**, while `exclude_channels` and the `.bin` engine use **positions**. They agree when channel numbers run 0, 1, 2, … with no gaps. They can disagree when:

- channels were disabled at acquisition, leaving gaps in the numbering;
- a recording spans more than one port: `A-000` and `B-000` both end in `0`, and the later one wins.

Check the log for dropped probe sites when either applies.

## `run_ks4.py`

```bat
run_ks4.py <settings.json>
```

1. Loads the probe with `kilosort.io.load_probe`.
2. Passes every other key of `settings.json` (except `probe` and `data_dtype`) as Kilosort4 settings.
3. Calls `kilosort.run_kilosort(...)`, writing phy output into `results_dir`.

It writes the same `ks4_status.json` and prints `KILOSORT4_DONE` / `KILOSORT4_ERROR`. One thing to know: the probe is loaded **before** the try block, so a bad probe file fails without writing a status file. If a `.bin` run leaves no status, check `ks4_run.log` for a probe error.

## `probe_tool.py`

```text
probe_tool.py list-library [--tag TAG]
probe_tool.py get-library <manufacturer> <probe_name> <out.json> [--name N] [--notes S] [--wiring w0,w1,...] [--n-chan K]
probe_tool.py generate <spec.json> <out.json>
probe_tool.py describe <in.json>
```

| Subcommand | Output |
| --- | --- |
| `list-library` | a JSON array of `{manufacturer, probes}`. Without probeinterface's listing helpers it falls back to a few manufacturers with empty probe lists |
| `get-library` | fetches the probe and writes a Kilosort4 probe `.json`; prints `{out, n_contacts}` |
| `generate` | builds a linear, multi-column or tetrode geometry from a spec and writes the same JSON |
| `describe` | prints positions, shank ids, device channel indices, `n_chan` and notes for a probe file |

Conversion to the Kilosort4 shape: `xc`, `yc` are the contact positions rounded to four decimals; `kcoords` are the shank ids mapped to integers in first-seen order; `chanMap` is the explicit `--wiring` if given, else the probe's device channel indices when they are all non-negative, else `0..n−1`; `n_chan` is `max(n, max(chanMap)+1)`.

On failure the script prints `PROBE_TOOL_ERROR: ...` and exits non-zero. MATLAB's `runProbeTool` turns that into `EphysPreprocessingApp:runProbeTool:Failed`, and raises `:NoSubcommand`, `:NoPython` or `:ScriptMissing` when the call itself is wrong. On success it decodes the **last** line of standard output that parses as JSON, and returns the raw text when no line does.

## Environment notes

- Conda does not need to be on `PATH`: MATLAB calls the environment's `python.exe` by full path. Setting **Conda env** wraps the call in `conda run -n <env>`, which does need `conda` on `PATH`.
- In blocking mode, output is captured and written to `ks4_run.log` after the process exits. In background mode it is redirected there live, with `PYTHONUNBUFFERED=1`, and the launcher's status is not Kilosort4's exit code: read `ks4_status.json`.
- A stale `ks4_status.json` is deleted before each launch, so its presence always describes the latest run.
- GPU is optional but much faster. Check with `python -c "import torch; print(torch.cuda.is_available())"`.
