The **Probe** tab manages Kilosort4 probe maps. Use it to pick the probe for each recording, set the config's default probe, and mark bad channels to leave out of sorting.

![Probe tab with a two-shank probe and one excluded channel](images/app-probe-tab.png)

## Probe maps

A probe map is a Kilosort4 probe `.json`: the site of every channel on the probe.

```json
{
  "notes":   "16-channel single-shank linear probe, 20 um spacing (example).",
  "chanMap": [0, 1, 2, 3],
  "xc":      [0, 0, 0, 0],
  "yc":      [0, 20, 40, 60],
  "kcoords": [0, 0, 0, 0],
  "n_chan":  4
}
```

| Field | Meaning |
| --- | --- |
| `chanMap` | **0-based** recording channel of each site. Site *k* is recording channel `chanMap(k)+1` |
| `xc`, `yc` | site positions, µm |
| `kcoords` | shank of each site (optional; all zeros when absent). Kilosort4 places templates per shank |
| `n_chan` | total channel count. Channel checks use the larger of `n_chan` and the number of sites |
| `notes` | free text, shown and editable in the probe table |

The repository ships these maps in [`pipeline/probes`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/probes), the default probe folder:

- `H64LP_4x16lin_probemap.json` (64 channels, 4 shanks);
- `Buzsaki64_5x12-H64LP_30mm.json` (64 channels, 5 shanks);
- `linear16_example.json` (16 channels, 1 shank).

Each map comes with a `<probe>.ks4.json` holding good Kilosort4 parameters for its layout; see [Optimize for probe](Sorting-Tab#optimize-for-probe).

## The probe list

| Control | Effect |
| --- | --- |
| **Probe folder** + **Browse...** + **Refresh** | lists every probe `*.json` in the folder (not in subfolders). `*.ks4.json` parameter files are not listed. The folder is an app preference |
| probe table: **Probe**, **Ch**, **Shanks**, **Depth (um)**, **Notes** | one row per map. **Depth** is the span of `yc`. Edit a **Notes** cell to write the note into the file; only the `notes` text changes, the rest of the file is left as it was |
| **Design probe (probeinterface)...** | opens the [probe designer](#the-probe-designer) |
| **Import probe .json into folder...** | copies a probe map (and its `.ks4.json`, if any) into the probe folder; asks before overwriting |
| **Edit probe .json...** | opens the selected map in the MATLAB editor |

Click a row to select a probe. **Probe info** (right) shows:

- the file, `n_chan`, the `chanMap` length and the shank count;
- whether the probe has a Kilosort4 parameter file;
- a channel-count check against the active dataset: `OK: probe 16 ch matches '<dataset>' (16 ch)` or `MISMATCH: …`.

The plot draws the sites by shank, with excluded channels as grey crosses. **Show channel numbers** labels each site with its 1-based recording channel.

## Assigning probes

| Control | Effect |
| --- | --- |
| **Assign to selected datasets** | sets the selected probe on the datasets ticked in the Project table, or on the active dataset when none are ticked |
| **Assign to all datasets** | sets the selected probe on every dataset, and applies the **Exclude channels** entry to all of them |
| **Default probe (config)** + **Use selected probe** | the config's default probe (`Probe.DefaultProbeFile`). The pipeline's `probe` step assigns it to every dataset that has no probe |
| **Save to manifests** | the probe step also writes that default assignment into each dataset's manifest (`Probe.WriteDefaultToManifest`) |

Assignments are saved in each dataset's manifest at once, so they survive a rescan and apply to scripts that run the same recordings. A channel-count mismatch is reported but never blocks you.

Choosing between the two ways:

- **One probe for the whole project:** set it as the **Default probe**.
- **Different probes per recording:** assign them per dataset. A dataset's own assignment always wins over the default.

The Probe button in the tab strip turns amber when some of the datasets a run would process (the ticked ones, or all when none are ticked) have no probe and no default is set.

## Excluding channels

**Dataset** + **Exclude channels** holds the active dataset's bad channels, as **1-based** recording channels (`1,5,32-40`). They are saved to the dataset's manifest when you commit the field (Enter, or click elsewhere). Entries beyond the dataset's channel count are ignored.

How exclusions reach each step:

| Step | Effect of excluded channels |
| --- | --- |
| Sorting (SpikeInterface engine) | passed to SpikeInterface together with its automatically detected bad channels. Both are removed or interpolated, following **Action** on the [Sorting tab](Sorting-Tab) |
| Sorting (native Kilosort4 engine) | a derived probe map without those sites is written next to the results; the original map is never changed |
| Signals | follows **Manifest exclusions** on the [Signals tab](Signals-Tab): `ignore`, `drop` or `interpolate` |
| Spikes (threshold detection) | skipped when **Channels** is *all except manifest exclusions* on the [Spikes tab](Spikes-Tab) |

## The probe designer

**Design probe (probeinterface)...** opens a window that builds a probe map from [probeinterface](https://github.com/SpikeInterface/probeinterface). You can start from a manufactured probe in its library or from a generated geometry, then wire each contact to an amplifier channel. The designer needs **Python exe** set on the [Sorting tab](Sorting-Tab): the `kilosort` environment has probeinterface.

![Probe designer with a generated two-column probe](images/probe-designer.png)

1. **Source:**
   - *From probeinterface library*: **Load list** fetches the manufacturers and probes. It needs internet the first time; probeinterface caches the library. Pick a probe (or type its name) and press **Fetch**.
   - *Generate geometry*: pick **Type** (*Linear*: `num_elec`, `ypitch`; *Multi-column*: `columns`, `per col`, `xpitch`, `ypitch`; *Tetrode*: `radius r`) and press **Build**.
2. **Wiring: contact -> Intan channel.** Each contact's **Device ch** is the **1-based** amplifier channel it is wired to. It starts from the probe's own channel indices.
   - Edit a cell, or use **Identity** (1..n), **Reverse** (n..1) or **Load map...**. **Load map...** accepts a `.csv`/`.txt` with one value per contact, a JSON array, or a JSON with a 0-based `chanMap`.
   - **Label ch** writes the channel numbers on the plot.
3. **Name** becomes the file name; characters other than letters, digits, `_`, `-` and `.` become `_`. **Notes** go into the file's `notes`.
4. **Save to probe folder** writes `<probe folder>/<Name>.json` and refreshes the probe list.
   - It asks before overwriting.
   - It refuses wiring that is not a positive whole number.
   - It asks before saving two contacts on the same channel.

The file it writes is a plain Kilosort4 probe map (0-based `chanMap`), so nothing downstream depends on probeinterface. Programmers: [API: ProbeDesignerApp](API-ProbeDesignerApp).

## Related

- [Sorting tab](Sorting-Tab#optimize-for-probe): Kilosort4 parameters saved per probe.
- [File formats: Kilosort4 probe JSON](File-Formats).
- [Architecture: channel indexing](Architecture#conventions).
