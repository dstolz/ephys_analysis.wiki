<!-- Generated from documentation/EphysPipelineApp.md ("## Review") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Review

Summarizes a sorted-output folder (the folder holding `params.py`): its units
per shank and label, their spike counts, rates, quality metrics, positions and
waveforms. Any sorter's output reads, as long as it is in phy's files:
Kilosort4's, a SpikeInterface sorter's (written in Kilosort4's layout, see
[Sorting](Sorting-Tab#sorting)) or a phy-curated copy of either. It reads the output as
saved and changes nothing but the unit notes. Every cluster is shown,
`noise` included. A folder
that belongs to the active dataset (under its folder or output folder, or its
pinned sorting folder) is read with `EphysDataset.readSortedUnits`, so units
carry their full labels (`su042_1255_260908T1039`, see
[Unit labels](#unit-labels)); any other folder, or a
dataset whose name does not match `Project.NamePattern`, is read with
`readPhyUnits` and its labels are only `<class><id>`.

![The Review tab with a unit selected](images/app-review-tab.png)

- **Datasets** (across the top, beside the loaded sort's **Summary**): one
  row per dataset the other tabs' **Dataset** boxes list (the ticked
  datasets, every one when none is ticked, and the active one), the active
  dataset's row selected. A click on a row makes that dataset active, here
  and on every other tab. Its columns show where each dataset's sorting
  stands, so you can see which have been curated without opening them:

  | Column | Shows |
  |---|---|
  | Dataset | its name |
  | Sorter | the sorter of the sort in use (the run's `settings.json`, else the folder's name); `missing` for a pinned folder that is not there, `-` for none |
  | Units, Good, MUA | the sort's clusters, and how many are labeled good and mua: phy's labels once curated (`cluster_group.tsv`), else the sorter's (`cluster_KSLabel.tsv`, `cluster_SILabel.tsv`), as the units table shows them |
  | phy saved | when phy last saved there (`cluster_info.tsv`, which phy writes on every save, else its `cluster_group.tsv`); `opened` when phy opened the sort but saved nothing; blank when phy has not touched it |
  | Sorts | how many sorts the **Sort** list has, filled in once the tab has shown the dataset (counting them walks its output folder) |

  A header click sorts the rows and is kept, like the other
  [sorted tables](App-Overview#sorted-tables); it never changes which dataset a click
  picks. The project may be on a slow share, so each dataset's sort is read
  once, and only while the tab is open (until then a row shows its name
  alone); a row is read again when its sort in use changes, when the tab
  shows that dataset or is opened again on it (so a save in phy shows),
  after **Open in phy** and **Use this sort**, when a sorting run starts or
  ends, and every row after a scan.
- The active dataset's own sorted output loads when the tab
  opens and whenever the active dataset changes while it is open: the
  folder pinned with **Use folder...** on the Sorting tab, else the run
  folder of the config's **Sorter** (`kilosort4`, or `si_<sorter>`), else
  its most recently changed sort. A dataset without sorted output clears
  the tab, and so does one whose hand-picked sorted-output folder is not
  there now: the tab says so, and no other sort stands in for it (the
  folder field is emptied, or names the missing folder).
- **Sort**: every sort the active dataset has, to review any of them. Its
  own comes first, marked **in use** (the one Export and the analysis
  read), then each other folder under its output folder that holds a sort
  (`spike_clusters.npy`): `kilosort4`, `si_<sorter>` for each
  SpikeInterface sorter run, a [sort sweep](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#unit-quality-metrics)'s variants, a
  copy. Each item names the folder (relative to the output folder;
  **pinned** and the full path for a pinned folder elsewhere), its sorter
  (the run's `settings.json`, else the folder's name) and its number of
  units. Choosing one loads it for review only: it changes nothing the
  other steps read. With a pinned folder that is not there, the list still
  offers the others.
- **Refresh** (beside Sort): reads the active dataset's row of the Datasets
  table, the **Sort** list and the sort shown (summary, units table, plots)
  again, and keeps the selected unit when the sort still has it. For after
  phy saved or a sorting run finished. With nothing shown, or the folder
  gone, it looks for the dataset's own sort again.
- **Use this sort** (beside Sort): makes the sort shown the active
  dataset's sorted output, as **Use folder...** on the Sorting tab does,
  so Export, the analysis, Visualize's units and phy from the Sorting tab
  read it, and the list marks it **in use**. The folder is pinned to the
  dataset (saved in its manifest), except the run folder of the config's
  **Sorter**, which is the auto association: for it the pin is cleared, as
  **Use auto** does. A folder from **Browse...** / **Load** that is not one
  of the dataset's sorts is used only after you confirm. The button is off
  while no sort is shown or the one shown is already in use.
- **Browse...** / **Load** accept any sorted-output folder, a dataset
  folder or a `kilosort4` folder (the folder itself, else its `kilosort4`
  subfolder); one that is not among the dataset's sorts is added to
  **Sort** as **other**. **Open folder in explorer**, **Open in phy** (green, **Open in phy (curated)**, for a sort curated in phy).
- **Phy command** (below them): the command both tabs' **Open in phy**
  run; preference `PhyCmd`, not part of the config. Blank = the `phy`
  executable of the `phy` conda env, found in the conda install that holds
  the Sorting tab's Python exe, the one `CONDA_EXE` names, or
  `%LOCALAPPDATA%\miniconda3`, `%USERPROFILE%\miniconda3` or
  `%USERPROFILE%\anaconda3`; else `conda run -n phy phy`. phy is started in
  the sorted-output folder with `pushd` and delayed expansion, so a folder
  whose path holds `&` or spaces, or a UNC folder, works.
- **Summary** (beside the Datasets table; it scrolls): the dataset key and label form (or the folder and why labels
  are short), the sorter and where the groups come from (curated in phy,
  Kilosort4's `KSLabel`, or a SpikeInterface sort's `SILabel`: good / mua by
  the good-unit criteria), Fs, the sorted time (**Sorted:** its length and
  span), channels, shanks, unit counts by label, total spikes, mean rate
  over the sorted time, units per shank.
- **Units table**: Unit, Group (phy's `cluster_group.tsv` when present, else
  `cluster_KSLabel.tsv`, or a SpikeInterface sort's `cluster_SILabel.tsv`), Shank, Ch (the peak channel's native name, else its
  recording channel number), X / Y (µm, the template center on the probe),
  #Spk, FR (Hz), Amp, Cont%, **QC** (meets the criteria: yes / no), the
  metrics it judges (ISIv: ISI violations ratio, Pres: presence ratio,
  Cutoff: amplitude cutoff, SNR), **Notes**. The quality metrics are
  computed when the sort loads ([`EphysDataset.unitQuality`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#unit-quality-metrics):
  the active dataset's sort with SNR from the recording's noise; any other
  folder without SNR, from the length of the `.bin` its `settings.json`
  names) and cached in the sort folder's `quality_metrics.json`; the
  Summary says how many units meet the criteria, or why the metrics could
  not be computed. Clicking a row focuses the plots, whose titles show the
  unit label; **Show all units** clears the focus. The table scrolls
  sideways. Click a header to sort: the sort is kept for every sort loaded
  and the next session, and right-click → **Clear sort** returns to cluster
  order ([Sorted tables](App-Overview#sorted-tables)). Rows are matched to units by the
  cluster id, so a click, a note and the selected row reach the right unit
  in any order.
- **Shanks** (the row above the table): a button per shank of the sort, as
  the Artifacts plot's **Shanks** row, in the same shank colors. Click one to
  hide or show its shank's units in the units table, the units-per-shank,
  firing-rate and amplitude plots (the last one shown stays on; the plots'
  subtitles say *on shank 1*). With two shanks or more, **All** shows every
  shank again. The Summary still counts every unit. A focused unit on a
  shank you hide is let go. The row keeps its selection when the next sort
  shown has the same shanks and its dataset the same probe file (its own,
  else the config's default probe); a different probe shows every shank
  again.
- **Good-unit criteria** (above the table): ISI ratio <, Presence >, Cutoff <,
  SNR >, Drift <, Rate > (blank = not applied), the config's
  `Sorting.Quality` (default 0.5, 0.9 and 0.1 for the first three, the
  Allen Institute's thresholds). Editing one judges the loaded units again at
  once, without computing their metrics again.
- **QC report**: writes the loaded sort's unit-quality page,
  `quality_report.html` in the results folder ([`writeUnitQualityReport`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#unit-quality-metrics):
  the criteria, a histogram per metric, a row per unit with its failed
  metrics marked, the good units first, each good unit's mean waveform),
  and opens it in the browser. Click a column header on the page to sort
  the table by it.
- **Notes**: the one editable column. Typing a note saves it at once to
  `cluster_notes.tsv` next to the sort (`EphysDataset.writeUnitNotes`), the
  file phy uses for a `notes` label, so the `notes` of the units
  `readSortedUnits` returns and `unitTable` carry it. A note that
  cannot be saved is put back, with an alert.
- **Plots**: the selected unit's inter-spike interval histogram (intervals up
  to 50 ms in 0.5 ms bins; those under the 1.5 ms refractory period in red,
  and the subtitle gives their share of all intervals) and autocorrelogram
  (±50 ms in 0.5 ms bins, as the rate in Hz of the unit's other spikes at each
  lag from one of its spikes; the refractory period is shaded and a dashed
  line marks the unit's mean firing rate, the level of no correlation); both
  ask for a unit when none is selected. Below them, amplitude vs time (at
  most 30,000 spikes, over the sorted time). Under the unit on its shank,
  smaller: units per shank (each shank's number in its color) and firing
  rate per unit (each bar in its shank's color). The shank colors are the
  Artifacts plot's and Visualize's *By shank*.
- **Waveform on plots** (the row above the interval and autocorrelogram
  plots): lays the selected unit's waveform on its peak channel over the
  interval, autocorrelogram and amplitude plots, in a box over a pale ground.
  It is **Off** by default.
  - **Mean** draws the mean (red), **Subsample** the spikes (thin blue lines;
    as many as the count beside Spikes under the shank plot, the same ones),
    **Mean + subsample** both. The box is captioned with the channel and the
    mean's peak-to-peak amplitude.
  - **at** puts the box at a compass point of each plot: North is the top edge,
    East the right, and so on round to North-west, with **Center**.
  - **scale** sizes the box: 1x is a third of the plot's width and height,
    0.25x to 3x.
  - It draws from the spikes the shank plot read, so changing it never reads
    again. Without the sorted `.bin` the template is drawn instead, whatever
    the mode.
- **Unit on its shank** (the large plot on the right): the selected
  unit's spikes at every site of the shank it was detected on (its peak
  channel's). Each site is drawn where it sits on the probe
  (`channel_positions.npy`) and labeled with its channel. The peak channel
  is drawn in red, and a scale bar gives amplitude and time.
  - **Spikes** draws the spikes as thin lines. The number beside it is how
    many to read, picked at random (the same ones each time).
  - **Mean ±** adds their mean with an error band: **SD**, **SEM** or
    **none**.
  - The spikes are cut from the sorted `.bin` (`params.py`'s `dat_path`) by
    [`EphysDataset.readPhyWaveforms`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#reading-sorted-units).
    They are prepared as Kilosort4 saw them, referenced and high-passed but
    not whitened, in the templates' units (µV when `settings.json` has
    `bin_scale`).
  - A unit's spikes are read once. Changing Spikes, Mean or the band redraws
    without reading again; changing the count reads again.
  - Spikes, the count, Mean ± and the band are kept between sessions
    (preference `ReviewShankOptions`).
  - When the `.bin` is not there (a Clean up removed it, or its disk is not
    connected), the unit's template is drawn in its place. The subtitle says
    so, and the status bar names the file.
- **Plot in new figure** (under the units table): draws the selected units
  in a new MATLAB figure, each on its own shank, side by side. Pick more than
  one row with Ctrl+click or Shift+click; they are drawn left to right in
  the order the table shows them. With no row selected, it draws the unit
  the plots focus on. Each unit is drawn as **Unit on its shank** draws it:
  every channel on its shank, with the Spikes, count, Mean and band set
  above that plot. Save or export the figure with its own File menu or
  toolbar.

![The units table scrolled to Notes](images/app-review-notes.png)

Firing rates are spike counts over the **sorted time**: from Kilosort4's
`tmin` to `min(tmax, the recording's end)` (the run's `settings.json`; 0 and
the end by default). The recording's length is the active dataset's when the
folder is its sort, else that of the `.bin` the settings name; only when
neither is known does the last spike end the span, and the summary says so.
The units struct also carries `ksChannel` (the peak
channel among the sorted channels), `channel` (the 1-based recording channel),
the peak site (`peakX`, `peakY`) and the class and identity fields.

## Unit labels

Every sorted unit read through a dataset carries a label that names its
recording as well as its cluster, so a unit taken out of its file still leads
back to the recording ([details](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysPipeline.md#unit-labels)):

```text
su042_1255_260908T1039
|  |   |    `------- recording start, to the minute (yyMMdd T HHmm)
|  |   `------------ subject
|  `---------------- cluster id, at least 3 digits
`------------------- class: su (phy "good") | mua | noise | uns (unsorted) | other
```

The subject and the start come from the dataset name through the
[name pattern](Project-Tab#name-pattern-and-token-columns): with the default pattern,
`SUBJ-ID-1255_260908_103949` gives the subject `SUBJ-ID-1255`; with
`SUBJ-ID-{SubjectID}_{Date:yyMMdd}_{Time:HHmmss}` it gives `1255`, and the
label above.

- A dataset whose name does not match the pattern cannot label its units:
  the Export step refuses to write them (plan status `error: unit identity`).
- Two recordings of one subject that start in the same minute would share
  labels: the plan marks them `error: unit label collision`.
- A folder browsed to here that does not belong to the active dataset, or a
  dataset whose name does not match the pattern, gets short labels (`su042`)
  on this tab.

To gather units across recordings into one table, see [Loading outputs](Loading-Outputs#all-units-in-one-table).
