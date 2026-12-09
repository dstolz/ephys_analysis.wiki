<!-- Generated from documentation/EphysPipelineApp.md ("## Probe") by tools/wiki/gen_pages.py. Edit that file, not this page: the next update replaces it. -->

# Probe

The Probe tab manages Kilosort4 probe maps: it picks the probe of each
recording, sets the config's default probe and probe rules, and marks the bad
channels to leave out.

![The Probe tab with the synthetic project's probe and one excluded channel](images/app-probe-tab.png)

<!-- toc -->
**Contents**

- [Probe maps](#probe-maps)
- [The probe list](#the-probe-list)
- [Assigning probes](#assigning-probes)
- [Excluding channels](#excluding-channels)
- [The probe designer](#the-probe-designer)

<!-- /toc -->

## Probe maps

A probe map is a Kilosort4 probe `.json`
([format](File-Formats#kilosort4-probe-json)): the site of every channel.
`chanMap` holds the 0-based recording channel of each site (a row of the
`.bin` Kilosort4 sorts), `xc` / `yc` its position in µm, `kcoords` its shank
(Kilosort4 places templates per shank), `n_chan` the channel count and
`notes` free text. The default folder,
[`pipeline/probes`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/probes/README.md), holds
`H64LP_4x16lin_probemap.json` (64 channels, 4 shanks),
`Buzsaki64_5x12-H64LP_30mm.json` (64 channels, 5 shanks) and
`linear16_example.json` (16 channels, 1 shank), each with a
`<probe>.ks4.json` of Kilosort4 parameters for its layout
([Optimize for probe](Sorting-Tab#optimize-for-probe)).

## The probe list

- **Probe folder** + **Browse...** + **Refresh** list every probe `*.json` in
  the folder (not recursive; a probe's `<probe>.ks4.json` parameter file and
  `<probe>.chanmap.json` channel-map sidecar are not listed). The folder is a
  preference (`ProbeFolder`). The **probe table** shows Probe, Ch, Shanks,
  Depth (µm, the span of `yc`) and Notes; the Notes cell is editable and
  written back into the file, where only the `notes` text changes.
- **Probe info** shows the file, `n_chan`, `chanMap` length, shank count,
  whether the probe has a Kilosort4 parameter file
  ([Optimize for probe](Sorting-Tab#optimize-for-probe)), and a channel-count check
  (`OK` / `MISMATCH`) against the active dataset. When Kilosort4 could not
  read the probe (`probeMapProblems`: no `kcoords`, an extra list, ...), the
  check line says why in red instead; `runKilosort` refuses the probe with the
  same reasons.
- The **preview plot** shows sites by shank; excluded sites are gray `x`.
  **Show channel numbers** labels each site with its 1-based channel.
  **Show kcoords** labels each site with its `kcoords` group (`k1`), or
  `12 (k1)` with the channel number when both are ticked.
- **Design probe (probeinterface)...** opens the
  [probe designer](#the-probe-designer); **Import probe .json into
  folder...** copies a probe map into the folder, and its `.ks4.json`
  parameter file and `.chanmap.json` sidecar too, when it has them (it asks
  before overwriting); **Edit probe .json...** opens the selected map in the
  MATLAB editor.
- **Map channels...** (also **File → Channel mapper...**) opens
  [`ChannelMapperApp`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ChannelMapperApp.md). It follows each site of a probe
  design through its package (NeuroNexus H32, H64LP ...) and headstage (Intan
  RHD2132, RHD2164 ...) to its recording row. It shows the map as a table you
  can copy and as pictures of the mated connectors, and exports the Kilosort4
  probe `.json` into this folder. Recording rows can come from the active
  dataset's channel numbers.

## Assigning probes

- **Assign to selected datasets** (the ticked rows, else the active dataset)
  / **Assign to all datasets** set `ProbeFile` (and, for all, the Exclude
  field) and write the manifests at once, so the assignments survive a rescan
  and apply to scripts that run the same recordings. A channel-count mismatch
  is reported but never blocks.
- **Default probe** (`Probe.DefaultProbeFile`) + **Use selected probe**: the
  probe used for every dataset that has none of its own (the probe check,
  sorting, the derived signals' bad-channel geometry, the Artifacts viewer's
  lanes); it is not assigned to them. **Save to manifests**
  (`Probe.WriteDefaultToManifest`) makes the run's probe check assign it and
  save it in their manifests.
- **Probe rules (by subject)**: a table of *Subject* pattern → *Probe file*
  (`Probe.RuleSubjects` / `Probe.RuleProbes`). The subject is the `SubjectID`
  token of the dataset name (Project → Name pattern); the pattern takes `*`
  and `?`, is not case sensitive, and `*` matches every dataset in the project.
  The first matching rule gives a dataset its probe. **Add rule (selected
  probe)** adds a row for the active dataset's subject and the probe selected
  above; edit the cells for a group of subjects (`su04*`). **Apply rules now**
  assigns the probe of the matching rule to every dataset that has none of its
  own and saves it in the manifest. With **Assign automatically**
  (`Probe.AutoAssign`) the rules are applied on every Scan and in the run's
  probe check. A dataset's own probe is never replaced, and a rule whose probe
  file is missing assigns nothing (the probe check reports it). Rules go
  before the default probe, which still covers the datasets no rule matches.
  **Remove rule** deletes the selected row.

One probe for the whole project: make it the default probe. Different probes
per recording: assign them per dataset, or by rules. A dataset's own probe
always wins. The Probe button in the tab strip turns amber while a selected
dataset has no probe, or a probe file that is not there.

## Excluding channels

**Dataset** + **Exclude channels** (1-based recording channels, `1,5,32-40`)
holds the exclusions of the active dataset, written to its manifest when the
field is committed (Enter, or a click elsewhere). The list is parsed
strictly: text that does not parse changes nothing, an alert says why and
the field shows the list in force again. Channels beyond the dataset's
channel count are dropped, and the status bar says so. **Apply to ticked
datasets** gives every dataset ticked in the Project table the field's list,
in place of its own, and writes their manifests; with none ticked it asks you
to tick some. A click on it commits the field first, so the active dataset
takes the list too. How exclusions reach each step:

| Step | Excluded channels |
| --- | --- |
| Sorting | stay in the `.bin`; their sites are taken out of a copy of the probe map, `<probe>_excluded.json` in the run folder, and the probe map itself is never changed ([EphysDataset → Channel exclusions](https://github.com/dstolz/ephys_analysis/blob/main/documentation/EphysDataset.md#channel-exclusions)) |
| Signals | follow **Manifest exclusions** on the [Signals](Signals-Tab#signals) tab (`Signals.ExcludeHandling`: `none`, `drop` or `interpolate`) |
| Spikes | are skipped when **Channels** is *all except manifest exclusions* on the [Spikes](Spikes-Tab#spikes) tab (`Spikes.Channels = "excludeManifest"`) |

## The probe designer

**Design probe (probeinterface)...** opens
[`ProbeDesignerApp`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ProbeDesignerApp.md), which builds a probe map from
[probeinterface](https://github.com/SpikeInterface/probeinterface): from a
manufactured probe in its library, or from a generated geometry (linear,
multi-column, tetrode). You wire each contact to an amplifier channel and
save a plain Kilosort4 probe `.json` into the probe folder, so nothing
downstream depends on probeinterface. The designer runs
[`probe_tool.py`](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#probe_toolpy) with the Sorting tab's
**Python exe** (the `kilosort` environment has probeinterface).

![The probe designer with a generated two-column probe](images/probe-designer.png)
