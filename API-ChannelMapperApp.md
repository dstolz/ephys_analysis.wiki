`ChannelMapperApp` is the channel mapper: a window that works out which recording row each probe site ends up on. A probe's sites reach the amplifier through a chain of parts, and each vendor documents only its own link: the probe's **package** (NeuroNexus H32, CM32, H64LP ...) routes site numbers to connector pins, the **headstage** (Intan RHD2132, RHD2164 ...) routes its pins to amplifier inputs, and the acquisition software stores the hardware channels as recording rows. The mapper composes that chain from the bank of hardware definitions in [`pipeline/hardware`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/hardware), shows each site's path as a table you can copy and as pictures of the probe and the mated connectors, and exports the Kilosort4 probe `.json` the pipeline needs, with a `<probe>.chanmap.json` sidecar that records the chain ([File formats](File-Formats#channel-map-sidecar-probechanmapjson)). The logic lives in two classes without a window: [`ChannelMap`](API-ChannelMap) (parse, mate, resolve, text, export) and [`HardwareBank`](API-HardwareBank) (read, check and save the bank).

Open it from the [Probe tab](Probe-Tab)'s **Map channels...** or the pipeline app's **File → Channel mapper...**, or on its own:

```matlab
ChannelMapperApp()                             % standalone
m = ChannelMapperApp(app, Dataset=d);          % from an EphysPipelineApp: its probe folder, datasets and Python
ChannelMapperApp(Mapping="H32_A1x32_RHD2132")  % a saved mapping
```

![The channel mapper on the bank's saved mapping H32_A1x32_RHD2132, site 1 selected](images/channel-mapper.png)

The walkthrough (the workflow, the bank, the mating convention, what is written) is [documentation/ChannelMapperApp.md](https://github.com/dstolz/ephys_analysis/blob/main/documentation/ChannelMapperApp.md). The mapper's **Help → Documentation** opens that file from the repository, or this page when the file is not there.

**Source:** [`pipeline/@ChannelMapperApp/`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/%40ChannelMapperApp). Tested by [`test_ChannelMapper.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_ChannelMapper.m), headlessly.

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/@ChannelMapperApp/ChannelMapperApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/ChannelMapperApp.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Non-public methods](#non-public-methods)
- [Method details](#method-details)
  - [ChannelMapperApp.ChannelMapperApp](#channelmapperappchannelmapperapp)
  - [ChannelMapperApp.applyMateEdit](#channelmapperappapplymateedit)
  - [ChannelMapperApp.applySelection](#channelmapperappapplyselection)
  - [ChannelMapperApp.build](#channelmapperappbuild)
  - [ChannelMapperApp.copyText](#channelmapperappcopytext)
  - [ChannelMapperApp.currentChain](#channelmapperappcurrentchain)
  - [ChannelMapperApp.defaultMatesNow](#channelmapperappdefaultmatesnow)
  - [ChannelMapperApp.delete](#channelmapperappdelete)
  - [ChannelMapperApp.drawFace](#channelmapperappdrawface)
  - [ChannelMapperApp.drawFaces](#channelmapperappdrawfaces)
  - [ChannelMapperApp.drawProbe](#channelmapperappdrawprobe)
  - [ChannelMapperApp.editorEntry](#channelmapperappeditorentry)
  - [ChannelMapperApp.editorGenerate](#channelmapperappeditorgenerate)
  - [ChannelMapperApp.editorImport](#channelmapperappeditorimport)
  - [ChannelMapperApp.editorRefresh](#channelmapperappeditorrefresh)
  - [ChannelMapperApp.exportKS4](#channelmapperappexportks4)
  - [ChannelMapperApp.fillCascade](#channelmapperappfillcascade)
  - [ChannelMapperApp.loadMapping](#channelmapperapploadmapping)
  - [ChannelMapperApp.loadPreferences](#channelmapperapploadpreferences)
  - [ChannelMapperApp.onBrowseBank](#channelmapperapponbrowsebank)
  - [ChannelMapperApp.onCascadeChanged](#channelmapperapponcascadechanged)
  - [ChannelMapperApp.onChainChanged](#channelmapperapponchainchanged)
  - [ChannelMapperApp.onClose](#channelmapperapponclose)
  - [ChannelMapperApp.onCopy](#channelmapperapponcopy)
  - [ChannelMapperApp.onCopyPath](#channelmapperapponcopypath)
  - [ChannelMapperApp.onEditEntry](#channelmapperapponeditentry)
  - [ChannelMapperApp.onEditorSave](#channelmapperapponeditorsave)
  - [ChannelMapperApp.onExportCSV](#channelmapperapponexportcsv)
  - [ChannelMapperApp.onExportKS4](#channelmapperapponexportks4)
  - [ChannelMapperApp.onFaceClick](#channelmapperapponfaceclick)
  - [ChannelMapperApp.onLoadMapping](#channelmapperapponloadmapping)
  - [ChannelMapperApp.onMateEdited](#channelmapperapponmateedited)
  - [ChannelMapperApp.onNewEntry](#channelmapperapponnewentry)
  - [ChannelMapperApp.onNewMapping](#channelmapperapponnewmapping)
  - [ChannelMapperApp.onProbeClick](#channelmapperapponprobeclick)
  - [ChannelMapperApp.onReloadBank](#channelmapperapponreloadbank)
  - [ChannelMapperApp.onResultEdited](#channelmapperapponresultedited)
  - [ChannelMapperApp.onResultRowSelected](#channelmapperapponresultrowselected)
  - [ChannelMapperApp.onRowsModeChanged](#channelmapperapponrowsmodechanged)
  - [ChannelMapperApp.onSaveMapping](#channelmapperapponsavemapping)
  - [ChannelMapperApp.onSetKCoords](#channelmapperapponsetkcoords)
  - [ChannelMapperApp.onUseDataset](#channelmapperapponusedataset)
  - [ChannelMapperApp.parseChannelList](#channelmapperappparsechannellist)
  - [ChannelMapperApp.pickFromList](#channelmapperapppickfromlist)
  - [ChannelMapperApp.promptText](#channelmapperappprompttext)
  - [ChannelMapperApp.refreshAll](#channelmapperapprefreshall)
  - [ChannelMapperApp.refreshBank](#channelmapperapprefreshbank)
  - [ChannelMapperApp.refreshMatesTable](#channelmapperapprefreshmatestable)
  - [ChannelMapperApp.refreshResultTable](#channelmapperapprefreshresulttable)
  - [ChannelMapperApp.resetKCoords](#channelmapperappresetkcoords)
  - [ChannelMapperApp.resolve](#channelmapperappresolve)
  - [ChannelMapperApp.restoreLastChain](#channelmapperapprestorelastchain)
  - [ChannelMapperApp.runProbeTool](#channelmapperapprunprobetool)
  - [ChannelMapperApp.saveMapping](#channelmapperappsavemapping)
  - [ChannelMapperApp.savePreferences](#channelmapperappsavepreferences)
  - [ChannelMapperApp.select](#channelmapperappselect)
  - [ChannelMapperApp.selectHeadstage](#channelmapperappselectheadstage)
  - [ChannelMapperApp.selectPackage](#channelmapperappselectpackage)
  - [ChannelMapperApp.selectProbe](#channelmapperappselectprobe)
  - [ChannelMapperApp.setKCoords](#channelmapperappsetkcoords)
  - [ChannelMapperApp.setOffset](#channelmapperappsetoffset)
  - [ChannelMapperApp.setOrientation](#channelmapperappsetorientation)
  - [ChannelMapperApp.setRows](#channelmapperappsetrows)
  - [ChannelMapperApp.setStatus](#channelmapperappsetstatus)
  - [ChannelMapperApp.updateTitle](#channelmapperappupdatetitle)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `App` | = `[]` |  | parent EphysPipelineApp, [] when standalone |
| `Bank` | `HardwareBank` = `HardwareBank.empty` |  |  |
| `Fig` | `matlab.ui.Figure` = `matlab.ui.Figure.empty` |  |  |
| `ProbeId` | `(1,1) string` = `""` |  | "" = no probe design (no geometry) |
| `PackageId` | `(1,1) string` = `""` |  |  |
| `HeadstageId` | `(1,1) string` = `""` |  |  |
| `HeadstageCount` | `(1,1) double` = `1` |  |  |
| `Offsets` | `(1,:) double` = `0` |  | channel offset of each headstage instance |
| `Mates` | `struct` = `struct('From', {}, 'To', {}, 'Orientation', {})` |  |  |
| `RowsMode` | `(1,1) string` = `"in-order"` |  | "in-order" \| "dataset" \| "custom" |
| `ChannelNumbers` | `(1,:) double` = `double.empty(1, 0)` |  |  |
| `DatasetName` | `(1,1) string` = `""` |  |  |
| `MappingName` | `(1,1) string` = `""` |  | the saved mapping last opened or saved |
| `KCoords` | `(:,1) double` = `zeros(0, 1)` |  | kcoords per site of the design, [] = the shanks |
| `KCoordsFor` | `(1,1) string` = `""` |  | the probe design KCoords was set for |
| `Result` | `struct` = `struct([])` |  | ChannelMap.resolve of the chain |
| `ResultOrder` | `(:,1) double` = `zeros(0, 1)` |  | Result.Table row of each ResultTable row |
| `Selection` | `struct` = `struct('site', NaN, 'face', "", 'cell', [NaN NaN])` |  |  |
| `FaceDraw` | `struct` = `struct([])` |  | one per drawn face (drawFaces) |
| `ProbeSites` | `struct` = `struct('X', [], 'Y', [], 'Site', [])` |  |  |
| `Applying` | `(1,1) logical` = `false` |  | true while controls are filled (ignore their callbacks) |
| `Syncing` | `(1,1) logical` = `false` |  | true while applySelection moves the selection |
| `Editor` | `struct` = `struct([])` |  | the open New / Edit entry dialog (onNewEntry) |
| `BankFolderField` | `matlab.ui.control.EditField` |  |  |
| `ProbeManDrop` | `matlab.ui.control.DropDown` |  |  |
| `ProbeChDrop` | `matlab.ui.control.DropDown` |  |  |
| `ProbeDrop` | `matlab.ui.control.DropDown` |  |  |
| `PackageDrop` | `matlab.ui.control.DropDown` |  |  |
| `InfoLabel` | `matlab.ui.control.Label` |  |  |
| `HsManDrop` | `matlab.ui.control.DropDown` |  |  |
| `HsChDrop` | `matlab.ui.control.DropDown` |  |  |
| `HsDrop` | `matlab.ui.control.DropDown` |  |  |
| `HsCountSpinner` | `matlab.ui.control.Spinner` |  |  |
| `MatesTable` | `matlab.ui.control.Table` |  |  |
| `RowsModeDrop` | `matlab.ui.control.DropDown` |  |  |
| `ChooseDatasetButton` | `matlab.ui.control.Button` |  |  |
| `CustomRowsField` | `matlab.ui.control.EditField` |  |  |
| `LabelModeDrop` | `matlab.ui.control.DropDown` |  |  |
| `SortDrop` | `matlab.ui.control.DropDown` |  |  |
| `KCoordSitesField` | `matlab.ui.control.EditField` |  |  |
| `KCoordGroupField` | `matlab.ui.control.NumericEditField` |  |  |
| `KCoordButtons` | `matlab.ui.control.Button` |  |  |
| `ResultTable` | `matlab.ui.control.Table` |  |  |
| `ExportButton` | `matlab.ui.control.Button` |  |  |
| `SaveMappingButton` | `matlab.ui.control.Button` |  |  |
| `TitleLabel` | `matlab.ui.control.Label` |  |  |
| `MateTitleLabel` | `matlab.ui.control.Label` |  |  |
| `ProbeAxes` | `matlab.ui.control.UIAxes` |  |  |
| `MateAxes` | `matlab.ui.control.UIAxes` |  |  |
| `SelMarker` | = `[]` |  | the ring on the selected site (ProbeAxes) |
| `PathLabel` | `matlab.ui.control.Label` |  |  |
| `ProblemsLabel` | `matlab.ui.control.Label` |  |  |
| `StatusLabel` | `matlab.ui.control.Label` |  |  |
| `Splash` | = `AppSplash.empty` |  | the startup window (AppSplash), closed once the window shows |
| `PrefGroup` | = `'ChannelMapperApp'` | Constant |  |
| `SidecarSuffix` | = `".chanmap.json"` | Constant |  |
| `WikiURL` | = `"https://github.com/dstolz/ephys_analysis/wiki/API-ChannelMapperApp"` | Constant |  |
| `DocFile` | = `"documentation/ChannelMapperApp.md"` | Constant |  |
| `Colors` | = `struct('signal', [0.85 0.91 1], 'GND', [0.55 0.55 0.55], 'REF', [0.70 0.90 0.70], 'PR', [0.85 0.75 0.95], 'NC', [1 1 1], …` | Constant | Cell colors: signal, GND, REF, PR, NC, GUIDE, selected |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = ChannelMapperApp(app, opts)`](#channelmapperappchannelmapperapp) | Map probe sites to headstage channels and recording rows. |

#### Public methods

| Method | Description |
| --- | --- |
| [`applyMateEdit(obj, k, column, value)`](#channelmapperappapplymateedit) | Change package connector K's mate: "Headstage", "HSConnector", "Orientation" or "Offset". |
| [`applySelection(obj)`](#channelmapperappapplyselection) | Show obj.Selection in the table, on the probe, on the faces and as a path. |
| [`build(obj)`](#channelmapperappbuild) | The window: toolbar, the chain on the left, the pictures on the right, a status bar. |
| [`txt = copyText(obj, format)`](#channelmapperappcopytext) | The result table as text ("tsv", "csv", "markdown", "matlab"), in the Sort order. |
| [`chain = currentChain(obj)`](#channelmapperappcurrentchain) | The chain the controls describe, as ChannelMap.resolve takes it. |
| [`defaultMatesNow(obj)`](#channelmapperappdefaultmatesnow) | Default mates and channel offsets for the chosen package and headstages. |
| [`delete(obj)`](#channelmapperappdelete) | Close the window (and its entry editor) with the object. |
| [`drawFaces(obj)`](#channelmapperappdrawfaces) | Each package connector over the headstage connector it mates with. |
| [`drawProbe(obj)`](#channelmapperappdrawprobe) | The probe's sites colored by kcoords group, labeled as Label sites by says. |
| [`raw = editorEntry(obj)`](#channelmapperappeditorentry) | The entry the editor describes, as a raw JSON struct (what saveEntry takes). |
| [`editorGenerate(obj)`](#channelmapperappeditorgenerate) | Fill the editor's sites table from the chosen generator. |
| [`editorImport(obj, source, file)`](#channelmapperappeditorimport) | Fill the editor's sites from probeinterface, a Kilosort4 probe .json or a CSV. |
| [`editorRefresh(obj)`](#channelmapperappeditorrefresh) | Re-parse the editor's current face (or sites), check the entry, draw the preview. |
| [`[probeFile, sidecar] = exportKS4(obj, file, opts)`](#channelmapperappexportks4) | Write the Kilosort4 probe .json and its .chanmap.json sidecar (no dialogs). |
| [`fillCascade(obj)`](#channelmapperappfillcascade) | Refill the probe, package and headstage dropdowns and the rows controls. |
| [`loadMapping(obj, what)`](#channelmapperapploadmapping) | Open a saved mapping: a bank mapping id, a mapping .json or a &lt;probe&gt;.chanmap.json. |
| [`loadPreferences(obj)`](#channelmapperapploadpreferences) | Restore the window's position (kept on screen). |
| [`onBrowseBank(obj)`](#channelmapperapponbrowsebank) | Use another hardware bank folder. |
| [`onCascadeChanged(obj, which)`](#channelmapperapponcascadechanged) | A probe / package / headstage dropdown, a filter or the count changed. |
| [`onChainChanged(obj, what)`](#channelmapperapponchainchanged) | The probe, package or headstage changed: fill in the rest, re-mate, resolve. |
| [`onClose(obj)`](#channelmapperapponclose) | Remember the preferences and close the window (and the object). |
| [`onCopy(obj, format)`](#channelmapperapponcopy) | Put the result table on the clipboard (Copy table / Copy CSV / Copy MATLAB). |
| [`onCopyPath(obj)`](#channelmapperapponcopypath) | Put the selected site's (or pin's) path on the clipboard. |
| [`onEditEntry(obj, kind)`](#channelmapperapponeditentry) | Open the entry editor on the selected probe design, package or headstage. |
| [`file = onEditorSave(obj)`](#channelmapperapponeditorsave) | Save the editor's entry to the bank, then choose it in the window. |
| [`onExportCSV(obj)`](#channelmapperapponexportcsv) | Write the result table to a .csv file. |
| [`onExportKS4(obj)`](#channelmapperapponexportks4) | Export button: confirm problems, choose the file, write it. |
| [`onFaceClick(obj, key, evt)`](#channelmapperapponfaceclick) | A click on a connector face: select the pin under it (and its site). |
| [`onLoadMapping(obj)`](#channelmapperapponloadmapping) | Choose a mapping from the bank, or a mapping / .chanmap.json file. |
| [`onMateEdited(obj, evt)`](#channelmapperapponmateedited) | A cell of the mates table was edited: change the chain and resolve. |
| [`ed = onNewEntry(obj, kind, base)`](#channelmapperapponnewentry) | Open the entry editor: a new headstage, package or probe design. |
| [`onNewMapping(obj)`](#channelmapperapponnewmapping) | Start an unsaved mapping from the current package: default mates, rows in order, kcoords = shanks. |
| [`onProbeClick(obj, evt)`](#channelmapperapponprobeclick) | A click on the probe picture: select the nearest site. |
| [`onReloadBank(obj)`](#channelmapperapponreloadbank) | Read the bank folder again and re-resolve (entries may have changed). |
| [`onResultEdited(obj, evt)`](#channelmapperapponresultedited) | A kcoords cell of the result table was edited: set that site's group. |
| [`onResultRowSelected(obj, evt)`](#channelmapperapponresultrowselected) | A row of the result table was selected: select its site. |
| [`onRowsModeChanged(obj)`](#channelmapperapponrowsmodechanged) | The Rows dropdown or the channel list changed. |
| [`onSaveMapping(obj, asNew)`](#channelmapperapponsavemapping) | Save mapping (to the name it has, else ask) / Save mapping as (always ask). |
| [`onSetKCoords(obj, how)`](#channelmapperapponsetkcoords) | The kcoords buttons: "set" the listed sites' group, "shanks" or "one" group. |
| [`onUseDataset(obj)`](#channelmapperapponusedataset) | Take the recording rows from a dataset's ChannelNumbers. |
| [`refreshAll(obj)`](#channelmapperapprefreshall) | Show obj.Result: table, probe, connector faces, info, problems, selection. |
| [`refreshBank(obj)`](#channelmapperapprefreshbank) | Show the bank folder and fill the dropdowns from the bank. |
| [`refreshMatesTable(obj)`](#channelmapperapprefreshmatestable) | One row per package connector: its headstage, connector, orientation, offset. |
| [`refreshResultTable(obj)`](#channelmapperapprefreshresulttable) | obj.Result.Table, in the Sort order, into the result table. |
| [`resetKCoords(obj)`](#channelmapperappresetkcoords) | Back to the design's shanks as the Kilosort4 kcoords groups. |
| [`R = resolve(obj)`](#channelmapperappresolve) | Resolve the chain the controls describe and show the result. |
| [`restoreLastChain(obj)`](#channelmapperapprestorelastchain) | Reopen the chain the window showed when it last closed. |
| [`result = runProbeTool(obj, varargin)`](#channelmapperapprunprobetool) | probe_tool.py through the parent app, or with the remembered Python. |
| [`file = saveMapping(obj, name, opts)`](#channelmapperappsavemapping) | Save the chain and its result to the bank as mappings/&lt;name&gt;.json (no dialogs). |
| [`savePreferences(obj)`](#channelmapperappsavepreferences) | Remember the window position, the bank folder and the chain. |
| [`select(obj, kind, key)`](#channelmapperappselect) | Select a site, a result-table row or a connector pin, everywhere. |
| [`selectHeadstage(obj, id, count)`](#channelmapperappselectheadstage) | Choose the headstage and how many of it (default: keep the count). |
| [`selectPackage(obj, id)`](#channelmapperappselectpackage) | Choose the package. |
| [`selectProbe(obj, id)`](#channelmapperappselectprobe) | Choose the probe design ("" = none); its package and a matching headstage follow. |
| [`setKCoords(obj, sites, group)`](#channelmapperappsetkcoords) | Put sites in a Kilosort4 kcoords group (no dialogs). |
| [`setOffset(obj, i, offset)`](#channelmapperappsetoffset) | Channel offset of headstage instance I. |
| [`setOrientation(obj, k, orientation)`](#channelmapperappsetorientation) | Orientation of package face K's mate; a two-connector pair re-pairs. |
| [`setRows(obj, mode, channelNumbers, datasetName)`](#channelmapperappsetrows) | How hardware channels become recording rows (no dialogs). |
| [`setStatus(obj, msg, isError)`](#channelmapperappsetstatus) | The status bar: the last action, red when it failed. |
| [`updateTitle(obj)`](#channelmapperappupdatetitle) | "Channel mapper - &lt;mapping&gt;" (or the package and headstage when unsaved). |

#### Static methods

| Method | Description |
| --- | --- |
| [`h = drawFace(ax, face, opts)`](#channelmapperappdrawface) | One connector face as a grid of labeled cells. |
| [`v = parseChannelList(txt)`](#channelmapperappparsechannellist) | "0-15, 17, 20:23" -&gt; [0 1 ... 15 17 20 21 22 23]. |
| [`[k, ok] = pickFromList(fig, titleText, items, prompt)`](#channelmapperapppickfromlist) | Choose one of ITEMS in a small modal window over FIG. |
| [`[value, ok] = promptText(fig, titleText, prompt, default)`](#channelmapperappprompttext) | Ask for one line of text in a small modal window over FIG. |

#### Non-public methods

| Method | Access | Description |
| --- | --- | --- |
| `s = onoff(tf)` | private folder | 'on' / 'off' for a logical. |
| `resetFlag(obj, name)` | private folder | Set a guard flag (Applying / Syncing) back to false; used with onCleanup. |
| `v = strsOf(S, name)` | private folder | A string field of every element of a struct array, as a row (empty for none). |

#### Method details

##### ChannelMapperApp.ChannelMapperApp

```matlab
obj = ChannelMapperApp(app, opts)
```

Map probe sites to headstage channels and recording rows.

Source: [pipeline/@ChannelMapperApp/ChannelMapperApp.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/ChannelMapperApp.m)

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `BankFolder` | `(1,1) string` | `""` |  |
| `Dataset` |  | `EphysDataset.empty` |  |
| `Mapping` | `(1,1) string` | `""` |  |
| `Splash` | `(1,1) logical` | `~batchStartupOptionUsed()` | no one watches a -batch run |

<details><summary>Help text</summary>

```text
  ChannelMapperApp() opens the channel mapper on its own;
  ChannelMapperApp(APP) opens it from an EphysPipelineApp (the
  Probe tab's Map channels button), which supplies the probe folder the
  export goes to, the project's datasets and the Python for
  probeinterface, and lists the exported probe.

  The window composes a chain from the hardware bank (HardwareBank,
  pipeline/hardware): a probe design, its package (NeuroNexus H32,
  H64LP ...), the headstage(s) it plugs into (Intan RHD2132, RHD2164 ...)
  and how the Omnetics connectors mate (reference or rotated). It shows
  each site's path to its hardware channel and recording row as a table
  you can copy (TSV for Excel, CSV, MATLAB) and as pictures of the probe
  and the mated connector faces (click a site, a pin or a table row),
  shows and edits each site's Kilosort4 kcoords group (its shank unless
  set by hand), saves the chain as a mapping, adds hardware to the bank,
  and writes the Kilosort4 probe .json (chanMap = the 0-based recording
  row of each site, kcoords = its group) with a <probe>.chanmap.json
  sidecar recording the chain.

  Options
    BankFolder  the hardware bank ("" = the last one used, else
                pipeline/hardware)
    Dataset     an EphysDataset: recording rows from its ChannelNumbers
    Mapping     a saved mapping's id or a mapping / sidecar file to open
    Splash      the startup window (AppSplash) while the window is
                built hidden and the bank read (default true; false
                under -batch)

  The dialog-free methods (selectProbe, selectPackage, selectHeadstage,
  setOrientation, setOffset, setRows, setKCoords, resetKCoords, select,
  exportKS4, saveMapping, loadMapping, copyText) do what the controls do; the buttons wrap them
  with the file dialogs and confirmations.

  See also ChannelMap, HardwareBank, EphysPipelineApp.onOpenChannelMapper.
```

</details>

##### ChannelMapperApp.applyMateEdit

```matlab
applyMateEdit(obj, k, column, value)
```

Change package connector K's mate: "Headstage", "HSConnector", "Orientation" or "Offset".

Source: [pipeline/@ChannelMapperApp/applyMateEdit.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/applyMateEdit.m)

<details><summary>Help text</summary>

```text
  Headstage and HSConnector take the table's labels ("#2 RHD2132-32ch",
  "top"; "(none)" unplugs it). An orientation change on a package whose
  connectors all go to one headstage re-pairs them all
  (ChannelMap.defaultMates: rotated pairs top with bottom); otherwise only
  that connector turns. Then the table is rebuilt and the chain resolved.
```

</details>

##### ChannelMapperApp.applySelection

```matlab
applySelection(obj)
```

Show obj.Selection in the table, on the probe, on the faces and as a path.

Source: [pipeline/@ChannelMapperApp/applySelection.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/applySelection.m)

<details><summary>Help text</summary>

```text
  The selected site's package pin and headstage pin turn amber (only the
  patches' FaceVertexCData rows change; nothing is redrawn), the ring
  moves onto the site, its table row is selected and scrolled to, and
  the path label reads ChannelMap.pathText. A pin without a site lights
  that pin and the one it meets. Syncing is set meanwhile, so setting
  the table's selection does not select again.
```

</details>

##### ChannelMapperApp.build

```matlab
build(obj)
```

The window: toolbar, the chain on the left, the pictures on the right, a status bar.

Source: [pipeline/@ChannelMapperApp/build.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/build.m)

<details><summary>Help text</summary>

```text
  Left, top to bottom: 1 Probe (manufacturer and channel filters, probe
  design, package, what they are), 2 Headstage (filters, headstage, how
  many), the mates table (which headstage connector each package
  connector plugs into, the orientation, the channel offset), 3 Recording
  rows (headstage channels in order, a dataset's channels, or a list),
  the label and sort choices, the Kilosort4 kcoords groups, the result
  table (its kcoords column is editable) and the copy buttons.
  Right: the probe's sites colored by kcoords group and the mated
  connector faces, the selected
  site's path and the chain's problems. Only grid layouts, so the window
  resizes on its own. The window is built hidden; the constructor shows
  it.
```

</details>

##### ChannelMapperApp.copyText

```matlab
txt = copyText(obj, format)
```

The result table as text ("tsv", "csv", "markdown", "matlab"), in the Sort order.

Source: [pipeline/@ChannelMapperApp/copyText.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/copyText.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `format` | `(1,1) string` | `"tsv"` |  |

<details><summary>Help text</summary>

```text
  Built from obj.Result.Table (ChannelMap.toText), never from the table
  control, so the numbers are exact.
```

</details>

##### ChannelMapperApp.currentChain

```matlab
chain = currentChain(obj)
```

The chain the controls describe, as ChannelMap.resolve takes it.

Source: [pipeline/@ChannelMapperApp/currentChain.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/currentChain.m)

<details><summary>Help text</summary>

```text
  Empty ([]) when the package or the headstage is missing from the bank.
```

</details>

##### ChannelMapperApp.defaultMatesNow

```matlab
defaultMatesNow(obj)
```

Default mates and channel offsets for the chosen package and headstages.

Source: [pipeline/@ChannelMapperApp/defaultMatesNow.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/defaultMatesNow.m)

<details><summary>Help text</summary>

```text
  Each package face takes the first free headstage face of its connector
  (ChannelMap.defaultMates, reference). Headstage instance i gets the
  offset (i-1) * (its highest channel + 1): a second RHD2132 counts on
  from 32, as the recording software numbers a second port.
```

</details>

##### ChannelMapperApp.delete

```matlab
delete(obj)
```

Close the window (and its entry editor) with the object.

##### ChannelMapperApp.drawFace

```matlab
h = drawFace(ax, face, opts)
```

One connector face as a grid of labeled cells.

Source: [pipeline/@ChannelMapperApp/drawFace.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/drawFace.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `ax` |  | *(required)* |  |
| `face` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Origin` | `(1,2) double` | `[0 0]` |  |
| `Mirror` | `(1,1) string` | `"none"` | `mustBeMember(opts.Mirror, ["none" "reference" "rotated"])` |
| `Caption` | `(1,1) string` | `""` |  |
| `ButtonDownFcn` |  | `[]` |  |
| `FontSize` | `(1,1) double` | `8` |  |

<details><summary>Help text</summary>

```text
  H = ChannelMapperApp.drawFace(AX, FACE, Origin=[x0 y0], Mirror=,
  Caption=, ButtonDownFcn=, FontSize=) draws FACE (a ChannelMap face)
  with cell (r, c) at x = x0 + c, y = y0 + r (row 1 on top when
  AX.YDir is 'reverse'). Mirror draws a female face in its male mate's
  frame, so mated pins share a column: "reference" puts (r, c) at
  column N+1-c, "rotated" at row R+1-r; "none" draws it as it is.
  One patch holds every cell (its FaceVertexCData row k colors cell k,
  k = sub2ind([R C], r, c)); one text call writes the labels (numbers,
  G, R, R1.., PR, nc); guide posts are hollow circles. H has fields
  Patch, Labels, Base (the cell colors), Rows, Cols, Origin, Mirror.
```

</details>

##### ChannelMapperApp.drawFaces

```matlab
drawFaces(obj)
```

Each package connector over the headstage connector it mates with.

Source: [pipeline/@ChannelMapperApp/drawFaces.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/drawFaces.m)

<details><summary>Help text</summary>

```text
  The package face (male) is drawn as its vendor drawing shows it; the
  headstage face (female) under it is drawn already mirrored into the
  package's frame (ChannelMapperApp.drawFace, Mirror = the orientation),
  so pins that touch share a column, and flipping the orientation
  visibly flips the lower face. The first package face's rows are at
  y = 1..R, x = 1..C. obj.FaceDraw keeps, per drawn face, its key
  ("package:<face>" or "headstage[i]:<face>"), patch, base colors and
  frame, for clicks and highlighting.
```

</details>

##### ChannelMapperApp.drawProbe

```matlab
drawProbe(obj)
```

The probe's sites colored by kcoords group, labeled as Label sites by says.

Source: [pipeline/@ChannelMapperApp/drawProbe.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/drawProbe.m)

<details><summary>Help text</summary>

```text
  A site's kcoords group is its shank unless set by hand. Sites that do
  not reach a recorded channel are gray x. Clicking a site (or near one)
  selects it; shift-clicking adds it to the kcoords Sites list. The selection ring (obj.SelMarker) is
  made here once and moved by applySelection.
```

</details>

##### ChannelMapperApp.editorEntry

```matlab
raw = editorEntry(obj)
```

The entry the editor describes, as a raw JSON struct (what saveEntry takes).

Source: [pipeline/@ChannelMapperApp/editorEntry.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/editorEntry.m)

<details><summary>Help text</summary>

```text
  A face that parsed is written as its canonical rows (guide posts
  included); one that did not keeps the pasted text, so its problem shows.
```

</details>

##### ChannelMapperApp.editorGenerate

```matlab
editorGenerate(obj)
```

Fill the editor's sites table from the chosen generator.

Source: [pipeline/@ChannelMapperApp/editorGenerate.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/editorGenerate.m)

<details><summary>Help text</summary>

```text
  Linear, Multi-column and Tetrode use the Sites / Pitch / Shanks /
  Columns / Spacing fields; Template takes a site-order template or a
  full NeuroNexus design name, whose pitch and shank spacing win over
  the fields (ChannelMap.sitesFromTemplate).
```

</details>

##### ChannelMapperApp.editorImport

```matlab
editorImport(obj, source, file)
```

Fill the editor's sites from probeinterface, a Kilosort4 probe .json or a CSV.

Source: [pipeline/@ChannelMapperApp/editorImport.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/editorImport.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `source` | `(1,1) string` | *(required)* | `mustBeMember(source, ["ks4" "csv" "probeinterface"])` |
| `file` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  editorImport("ks4", FILE)  sites numbered by their order in the file
                             (kcoords 0.. become shanks 1..)
  editorImport("csv", FILE)  columns site, x, y and (optional) shank
  editorImport("probeinterface", "manufacturer/probe")  fetched with
      probe_tool.py get-contacts; its contact ids are the site numbers
      when they are all whole numbers, else the contacts are numbered in
      order (and the notes say so)
  Without FILE a dialog asks. The notes record where the geometry came from.
```

</details>

##### ChannelMapperApp.editorRefresh

```matlab
editorRefresh(obj)
```

Re-parse the editor's current face (or sites), check the entry, draw the preview.

Source: [pipeline/@ChannelMapperApp/editorRefresh.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/editorRefresh.m)

<details><summary>Help text</summary>

```text
  The face's pasted rows are parsed against its connector (guide posts
  put back when left out); the grid shows the parsed cells. The whole
  entry is then checked (HardwareBank.normalize + problems): the check
  label lists the problems in red, or says it is ready in green.
```

</details>

##### ChannelMapperApp.exportKS4

```matlab
[probeFile, sidecar] = exportKS4(obj, file, opts)
```

Write the Kilosort4 probe .json and its .chanmap.json sidecar (no dialogs).

Source: [pipeline/@ChannelMapperApp/exportKS4.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/exportKS4.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `file` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `DropUnmapped` | `(1,1) logical` | `true` |  |
| `NChan` | `(1,1) double` | `NaN` |  |
| `Notes` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [PROBEFILE, SIDECAR] = APP.exportKS4(FILE) writes the resolved chain
  through ChannelMap.exportKS4: sites that reach no recorded channel are
  left out and named in the notes unless DropUnmapped=false. The
  sidecar's mapping is named after the file. A parent app lists the new
  probe (refreshProbeList). Options DropUnmapped, NChan, Notes as
  ChannelMap.exportKS4.
```

</details>

##### ChannelMapperApp.fillCascade

```matlab
fillCascade(obj)
```

Refill the probe, package and headstage dropdowns and the rows controls.

Source: [pipeline/@ChannelMapperApp/fillCascade.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/fillCascade.m)

<details><summary>Help text</summary>

```text
  Items read "<manufacturer> · <name> (<channels> ch)", "!" marking an
  entry with problems; ItemsData are the entry ids, with a leading
  "(none)" so Items is never empty. The chosen entries stay listed even
  when a filter would hide them. Setting Items / Value from code does not
  fire ValueChangedFcn; Applying is set anyway, for safety.
```

</details>

##### ChannelMapperApp.loadMapping

```matlab
loadMapping(obj, what)
```

Open a saved mapping: a bank mapping id, a mapping .json or a &lt;probe&gt;.chanmap.json.

Source: [pipeline/@ChannelMapperApp/loadMapping.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/loadMapping.m)

<details><summary>Help text</summary>

```text
  The window takes the mapping's probe, package, headstage (and how
  many), channel offsets, mates, recording rows and kcoords, and
  resolves it.
  Errors ChannelMapperApp:NoMapping when WHAT is neither,
  HardwareBank:NotFound when the bank lacks a device it names.
```

</details>

##### ChannelMapperApp.loadPreferences

```matlab
loadPreferences(obj)
```

Restore the window's position (kept on screen).

Source: [pipeline/@ChannelMapperApp/loadPreferences.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/loadPreferences.m)

<details><summary>Help text</summary>

```text
  Preferences (group ChannelMapperApp): FigurePosition, BankFolder (read
  by the constructor) and LastChain (restoreLastChain).
```

</details>

##### ChannelMapperApp.onBrowseBank

```matlab
onBrowseBank(obj)
```

Use another hardware bank folder.

Source: [pipeline/@ChannelMapperApp/onBrowseBank.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onBrowseBank.m)

##### ChannelMapperApp.onCascadeChanged

```matlab
onCascadeChanged(obj, which)
```

A probe / package / headstage dropdown, a filter or the count changed.

Source: [pipeline/@ChannelMapperApp/onCascadeChanged.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onCascadeChanged.m)

##### ChannelMapperApp.onChainChanged

```matlab
onChainChanged(obj, what)
```

The probe, package or headstage changed: fill in the rest, re-mate, resolve.

Source: [pipeline/@ChannelMapperApp/onChainChanged.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onChainChanged.m)

<details><summary>Help text</summary>

```text
  A probe brings its defaultPackage (or a package with its channel
  count). A package whose channel count the headstages do not match
  brings the headstage it was verified with, else the first with its
  channel count, else two of a headstage with half of it. The mates are
  then the default ones (reference; ChannelMap.defaultMates) and each
  headstage instance gets a channel offset past the one before. kcoords
  set by hand are dropped when the probe design changes.
```

</details>

##### ChannelMapperApp.onClose

```matlab
onClose(obj)
```

Remember the preferences and close the window (and the object).

Source: [pipeline/@ChannelMapperApp/onClose.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onClose.m)

##### ChannelMapperApp.onCopy

```matlab
onCopy(obj, format)
```

Put the result table on the clipboard (Copy table / Copy CSV / Copy MATLAB).

Source: [pipeline/@ChannelMapperApp/onCopy.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onCopy.m)

##### ChannelMapperApp.onCopyPath

```matlab
onCopyPath(obj)
```

Put the selected site's (or pin's) path on the clipboard.

Source: [pipeline/@ChannelMapperApp/onCopyPath.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onCopyPath.m)

##### ChannelMapperApp.onEditEntry

```matlab
onEditEntry(obj, kind)
```

Open the entry editor on the selected probe design, package or headstage.

Source: [pipeline/@ChannelMapperApp/onEditEntry.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onEditEntry.m)

<details><summary>Help text</summary>

```text
  Saving under the same name replaces the entry (after asking); under
  another name it adds a copy.
```

</details>

##### ChannelMapperApp.onEditorSave

```matlab
file = onEditorSave(obj)
```

Save the editor's entry to the bank, then choose it in the window.

Source: [pipeline/@ChannelMapperApp/onEditorSave.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onEditorSave.m)

<details><summary>Help text</summary>

```text
  Refused while the entry has problems (the editor's check label lists
  them). Replacing an existing entry asks first. FILE is the file
  written ("" when nothing was saved).
```

</details>

##### ChannelMapperApp.onExportCSV

```matlab
onExportCSV(obj)
```

Write the result table to a .csv file.

Source: [pipeline/@ChannelMapperApp/onExportCSV.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onExportCSV.m)

##### ChannelMapperApp.onExportKS4

```matlab
onExportKS4(obj)
```

Export button: confirm problems, choose the file, write it.

Source: [pipeline/@ChannelMapperApp/onExportKS4.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onExportKS4.m)

<details><summary>Help text</summary>

```text
  Starts in the parent's probe folder (pipeline/probes standalone). The
  file dialog asks before replacing a file.
```

</details>

##### ChannelMapperApp.onFaceClick

```matlab
onFaceClick(obj, key, evt)
```

A click on a connector face: select the pin under it (and its site).

Source: [pipeline/@ChannelMapperApp/onFaceClick.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onFaceClick.m)

<details><summary>Help text</summary>

```text
  KEY is the face ("package:main", "headstage[1]:top"); EVT carries
  IntersectionPoint, which the face's frame (drawFace) turns back into
  the face's own (row, column). Right clicks are ignored.
```

</details>

##### ChannelMapperApp.onLoadMapping

```matlab
onLoadMapping(obj)
```

Choose a mapping from the bank, or a mapping / .chanmap.json file.

Source: [pipeline/@ChannelMapperApp/onLoadMapping.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onLoadMapping.m)

##### ChannelMapperApp.onMateEdited

```matlab
onMateEdited(obj, evt)
```

A cell of the mates table was edited: change the chain and resolve.

Source: [pipeline/@ChannelMapperApp/onMateEdited.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onMateEdited.m)

##### ChannelMapperApp.onNewEntry

```matlab
ed = onNewEntry(obj, kind, base)
```

Open the entry editor: a new headstage, package or probe design.

Source: [pipeline/@ChannelMapperApp/onNewEntry.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onNewEntry.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `kind` | `(1,1) string` | `""` |  |
| `base` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  ED = APP.onNewEntry(KIND) opens an empty editor ("" asks which kind);
  APP.onNewEntry(KIND, BASE) starts from the bank entry BASE (Edit or
  copy: saving under another name adds a new entry). The editor state
  is obj.Editor (ED is a copy of it).

  Headstage / package: the header (name, manufacturer, channels, model,
  source, notes; a headstage's channel label and hardware range), then
  per face its id and connector, a "Paste rows" box (one vendor row per
  line, top row first, parsed by ChannelMap.parseRow; guide posts may be
  left out), the parsed grid (editable cells) and a preview.
  Probe design: the sites table (Site, X, Y, Shank), generators
  (ChannelMap.sitesFromTemplate), imports (probeinterface, a Kilosort4
  probe .json, a CSV of site,x,y,shank) and a preview.
  The checks (HardwareBank.problems) run on every change; Save to bank
  is refused while there are problems (onEditorSave).
```

</details>

##### ChannelMapperApp.onNewMapping

```matlab
onNewMapping(obj)
```

Start an unsaved mapping from the current package: default mates, rows in order, kcoords = shanks.

Source: [pipeline/@ChannelMapperApp/onNewMapping.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onNewMapping.m)

##### ChannelMapperApp.onProbeClick

```matlab
onProbeClick(obj, evt)
```

A click on the probe picture: select the nearest site.

Source: [pipeline/@ChannelMapperApp/onProbeClick.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onProbeClick.m)

<details><summary>Help text</summary>

```text
  A shift-click also adds the site to the kcoords Sites list.
```

</details>

##### ChannelMapperApp.onReloadBank

```matlab
onReloadBank(obj)
```

Read the bank folder again and re-resolve (entries may have changed).

Source: [pipeline/@ChannelMapperApp/onReloadBank.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onReloadBank.m)

##### ChannelMapperApp.onResultEdited

```matlab
onResultEdited(obj, evt)
```

A kcoords cell of the result table was edited: set that site's group.

Source: [pipeline/@ChannelMapperApp/onResultEdited.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onResultEdited.m)

<details><summary>Help text</summary>

```text
  Only the kcoords column is editable. A value that is not a whole number
  from 0 is refused and the table shows the old one again.
```

</details>

##### ChannelMapperApp.onResultRowSelected

```matlab
onResultRowSelected(obj, evt)
```

A row of the result table was selected: select its site.

Source: [pipeline/@ChannelMapperApp/onResultRowSelected.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onResultRowSelected.m)

<details><summary>Help text</summary>

```text
  With SelectionType 'row' the event has one index row per column, so
  the row is unique(evt.Indices(:, 1)). Ignored while applySelection
  sets the table's selection itself.
```

</details>

##### ChannelMapperApp.onRowsModeChanged

```matlab
onRowsModeChanged(obj)
```

The Rows dropdown or the channel list changed.

Source: [pipeline/@ChannelMapperApp/onRowsModeChanged.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onRowsModeChanged.m)

##### ChannelMapperApp.onSaveMapping

```matlab
onSaveMapping(obj, asNew)
```

Save mapping (to the name it has, else ask) / Save mapping as (always ask).

Source: [pipeline/@ChannelMapperApp/onSaveMapping.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onSaveMapping.m)

##### ChannelMapperApp.onSetKCoords

```matlab
onSetKCoords(obj, how)
```

The kcoords buttons: "set" the listed sites' group, "shanks" or "one" group.

Source: [pipeline/@ChannelMapperApp/onSetKCoords.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onSetKCoords.m)

<details><summary>Help text</summary>

```text
  Set takes the Sites field (site numbers and ranges, e.g. 1-16, 33:48;
  shift-clicking a site on the probe adds it), else the selected site,
  and gives them the group in the Group field.
```

</details>

##### ChannelMapperApp.onUseDataset

```matlab
onUseDataset(obj)
```

Take the recording rows from a dataset's ChannelNumbers.

Source: [pipeline/@ChannelMapperApp/onUseDataset.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/onUseDataset.m)

<details><summary>Help text</summary>

```text
  From the pipeline app: pick one of the project's datasets.
  Standalone: choose a recording folder, read as an EphysDataset.
```

</details>

##### ChannelMapperApp.parseChannelList

```matlab
v = parseChannelList(txt)
```

"0-15, 17, 20:23" -&gt; [0 1 ... 15 17 20 21 22 23].

Source: [pipeline/@ChannelMapperApp/parseChannelList.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/parseChannelList.m)

<details><summary>Help text</summary>

```text
  Items are separated by commas, semicolons or spaces; an item is a
  whole number, a range a-b or a:b (descending when b < a), or a:step:b.
  Errors ChannelMapperApp:BadList.
```

</details>

##### ChannelMapperApp.pickFromList

```matlab
[k, ok] = pickFromList(fig, titleText, items, prompt)
```

Choose one of ITEMS in a small modal window over FIG.

Source: [pipeline/@ChannelMapperApp/pickFromList.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/pickFromList.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` |  | *(required)* |  |
| `titleText` | `(1,1) string` | *(required)* |  |
| `items` | `(1,:) string` | *(required)* |  |
| `prompt` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [K, OK] = ChannelMapperApp.pickFromList(FIG, TITLE, ITEMS, PROMPT)
  returns the index of the chosen item; OK is false when canceled.
```

</details>

##### ChannelMapperApp.promptText

```matlab
[value, ok] = promptText(fig, titleText, prompt, default)
```

Ask for one line of text in a small modal window over FIG.

Source: [pipeline/@ChannelMapperApp/promptText.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/promptText.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `fig` |  | *(required)* |  |
| `titleText` | `(1,1) string` | *(required)* |  |
| `prompt` | `(1,1) string` | *(required)* |  |
| `default` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  [VALUE, OK] = ChannelMapperApp.promptText(FIG, TITLE, PROMPT, DEFAULT);
  OK is false when it was canceled or closed.
```

</details>

##### ChannelMapperApp.refreshAll

```matlab
refreshAll(obj)
```

Show obj.Result: table, probe, connector faces, info, problems, selection.

Source: [pipeline/@ChannelMapperApp/refreshAll.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/refreshAll.m)

<details><summary>Help text</summary>

```text
  The selected site stays selected when the new result still has it.
```

</details>

##### ChannelMapperApp.refreshBank

```matlab
refreshBank(obj)
```

Show the bank folder and fill the dropdowns from the bank.

Source: [pipeline/@ChannelMapperApp/refreshBank.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/refreshBank.m)

<details><summary>Help text</summary>

```text
  Setting Items / Value from code does not fire ValueChangedFcn, so this
  never changes the chain; the caller resolves when it needs to.
```

</details>

##### ChannelMapperApp.refreshMatesTable

```matlab
refreshMatesTable(obj)
```

One row per package connector: its headstage, connector, orientation, offset.

Source: [pipeline/@ChannelMapperApp/refreshMatesTable.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/refreshMatesTable.m)

<details><summary>Help text</summary>

```text
  Headstage, HS connector and Orientation are categorical, so the cells
  are dropdowns; a package connector without a mate shows "(none)".
  Rebuilt from the chain's state, so call it after the state changes,
  not while the user edits.
```

</details>

##### ChannelMapperApp.refreshResultTable

```matlab
refreshResultTable(obj)
```

obj.Result.Table, in the Sort order, into the result table.

Source: [pipeline/@ChannelMapperApp/refreshResultTable.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/refreshResultTable.m)

<details><summary>Help text</summary>

```text
  Columns: Site, Row 0 (chanMap), Row 1 (as the Probe tab shows it),
  shank, kcoords (editable when there is a probe design; bold blue where
  it is not the shank), the hardware channel, the headstage input, the
  headstage and package pins (with the connector in brackets when the
  device has several), x, y and a flag. Rows that do not reach a recorded
  channel are gray.
  obj.ResultOrder maps a table row back to its Result.Table row (the
  table is sorted by the Sort dropdown, not by clicking a header, so rows
  stay put).
```

</details>

##### ChannelMapperApp.resetKCoords

```matlab
resetKCoords(obj)
```

Back to the design's shanks as the Kilosort4 kcoords groups.

Source: [pipeline/@ChannelMapperApp/resetKCoords.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/resetKCoords.m)

##### ChannelMapperApp.resolve

```matlab
R = resolve(obj)
```

Resolve the chain the controls describe and show the result.

Source: [pipeline/@ChannelMapperApp/resolve.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/resolve.m)

<details><summary>Help text</summary>

```text
  R (also obj.Result) is ChannelMap.resolve's struct, empty when the
  chain is incomplete.
```

</details>

##### ChannelMapperApp.restoreLastChain

```matlab
restoreLastChain(obj)
```

Reopen the chain the window showed when it last closed.

Source: [pipeline/@ChannelMapperApp/restoreLastChain.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/restoreLastChain.m)

<details><summary>Help text</summary>

```text
  Falls back to the bank's first saved mapping, then to its first
  package, when there is no remembered chain or its hardware is gone.
```

</details>

##### ChannelMapperApp.runProbeTool

```matlab
result = runProbeTool(obj, varargin)
```

probe_tool.py through the parent app, or with the remembered Python.

Source: [pipeline/@ChannelMapperApp/runProbeTool.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/runProbeTool.m)

<details><summary>Help text</summary>

```text
  From the pipeline app this is its runProbeTool (the Kilosort
  tab's Python and conda env). Standalone it runs
  EphysPipelineApp.runProbeToolWith with the Python the
  pipeline app last used (its PythonExe preference), and errors
  ChannelMapperApp:NoPython when there is none.
```

</details>

##### ChannelMapperApp.saveMapping

```matlab
file = saveMapping(obj, name, opts)
```

Save the chain and its result to the bank as mappings/&lt;name&gt;.json (no dialogs).

Source: [pipeline/@ChannelMapperApp/saveMapping.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/saveMapping.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Overwrite` | `(1,1) logical` | `false` |  |
| `Notes` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  Errors HardwareBank:Exists unless Overwrite=true, HardwareBank:Invalid
  when the bank does not have a device the chain names.
```

</details>

##### ChannelMapperApp.savePreferences

```matlab
savePreferences(obj)
```

Remember the window position, the bank folder and the chain.

Source: [pipeline/@ChannelMapperApp/savePreferences.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/savePreferences.m)

<details><summary>Help text</summary>

```text
  Called when the window closes (onClose), never from delete, so a test
  that deletes the object leaves the preferences alone.
```

</details>

##### ChannelMapperApp.select

```matlab
select(obj, kind, key)
```

Select a site, a result-table row or a connector pin, everywhere.

Source: [pipeline/@ChannelMapperApp/select.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/select.m)

<details><summary>Help text</summary>

```text
  select("site", 18); select("row", 3) (a row of the table as shown);
  select("cell", struct('face', "package:main", 'cell', [1 3])). A pin
  that carries a site selects that site (a headstage pin selects the site
  wired to it); a GND / REF / unused pin selects just that pin and the
  pin it meets. select("none") clears it.
```

</details>

##### ChannelMapperApp.selectHeadstage

```matlab
selectHeadstage(obj, id, count)
```

Choose the headstage and how many of it (default: keep the count).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `id` | `(1,1) string` | *(required)* |  |
| `count` | `double` | `[]` |  |

##### ChannelMapperApp.selectPackage

```matlab
selectPackage(obj, id)
```

Choose the package.

##### ChannelMapperApp.selectProbe

```matlab
selectProbe(obj, id)
```

Choose the probe design ("" = none); its package and a matching headstage follow.

##### ChannelMapperApp.setKCoords

```matlab
setKCoords(obj, sites, group)
```

Put sites in a Kilosort4 kcoords group (no dialogs).

Source: [pipeline/@ChannelMapperApp/setKCoords.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/setKCoords.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `sites` |  | *(required)* |  |
| `group` | `double` | *(required)* |  |

<details><summary>Help text</summary>

```text
  APP.setKCoords(SITES, GROUP) gives the probe design's sites SITES (site
  numbers, or "all") the kcoords GROUP, a whole number from 0. GROUP may
  also hold one value per site. The other sites keep theirs. When every
  site ends up in its shank's group again, the window goes back to the
  shanks (resetKCoords). Errors ChannelMapperApp:NoProbe (no probe
  design), ChannelMapperApp:BadSite (a site the design does not have),
  ChannelMapperApp:BadKCoords.
```

</details>

##### ChannelMapperApp.setOffset

```matlab
setOffset(obj, i, offset)
```

Channel offset of headstage instance I.

##### ChannelMapperApp.setOrientation

```matlab
setOrientation(obj, k, orientation)
```

Orientation of package face K's mate; a two-connector pair re-pairs.

##### ChannelMapperApp.setRows

```matlab
setRows(obj, mode, channelNumbers, datasetName)
```

How hardware channels become recording rows (no dialogs).

Source: [pipeline/@ChannelMapperApp/setRows.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/setRows.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `mode` | `(1,1) string` | *(required)* | `mustBeMember(mode, ["in-order" "dataset" "custom"])` |
| `channelNumbers` | `double` | `double.empty(1, 0)` |  |
| `datasetName` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  setRows("in-order")  every headstage channel of the chain, ascending
  setRows("dataset", CHANNELNUMBERS, NAME)  a dataset's ChannelNumbers
  setRows("custom", CHANNELNUMBERS)  0-based hardware channels in
  recording order
```

</details>

##### ChannelMapperApp.setStatus

```matlab
setStatus(obj, msg, isError)
```

The status bar: the last action, red when it failed.

Source: [pipeline/@ChannelMapperApp/setStatus.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/setStatus.m)

##### ChannelMapperApp.updateTitle

```matlab
updateTitle(obj)
```

"Channel mapper - &lt;mapping&gt;" (or the package and headstage when unsaved).

Source: [pipeline/@ChannelMapperApp/updateTitle.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/@ChannelMapperApp/updateTitle.m)
