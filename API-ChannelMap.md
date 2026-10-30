`ChannelMap` holds the channel mapper's logic as static methods, with no window: it parses a vendor's connector rows into faces, mates a package's connectors with a headstage's (`"reference"`: the column mirror, or `"rotated"`: turned 180°), resolves each probe site through the chain to a hardware channel and a recording row, writes the result as text (TSV, CSV, Markdown or MATLAB), and exports a Kilosort4 probe `.json` with its `.chanmap.json` sidecar (`exportKS4`). [`ChannelMapperApp`](API-ChannelMapperApp) is the window on top of it, and [`HardwareBank`](API-HardwareBank) supplies the parts. Hardware channels are 0-based, as `EphysReader.ChannelNumbers`; Kilosort4's `chanMap` is the 0-based recording row of each site ([Probe tab](Probe-Tab), [Python drivers](https://github.com/dstolz/ephys_analysis/blob/main/documentation/python-drivers.md#channel-numbering-caveat)).

**Source:** [`pipeline/ChannelMap.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ChannelMap.m). Tested by [`test_ChannelMapper.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/test_ChannelMapper.m), whose golden chains include H32 + RHD2132 (probeinterface's `H32>RHD2132`) and H64LP + RHD2164 (`H64LP_4x16lin_probemap.json`).

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/ChannelMap.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ChannelMap.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Method details](#method-details)
  - [ChannelMap.ChannelMap](#channelmapchannelmap)
  - [ChannelMap.canonicalToken](#channelmapcanonicaltoken)
  - [ChannelMap.cellClass](#channelmapcellclass)
  - [ChannelMap.defaultMates](#channelmapdefaultmates)
  - [ChannelMap.emptyFaces](#channelmapemptyfaces)
  - [ChannelMap.exportKS4](#channelmapexportks4)
  - [ChannelMap.faceFromRows](#channelmapfacefromrows)
  - [ChannelMap.fillChain](#channelmapfillchain)
  - [ChannelMap.kcoordsProblem](#channelmapkcoordsproblem)
  - [ChannelMap.makeFace](#channelmapmakeface)
  - [ChannelMap.mappingStruct](#channelmapmappingstruct)
  - [ChannelMap.mate](#channelmapmate)
  - [ChannelMap.mateProblems](#channelmapmateproblems)
  - [ChannelMap.parseDesignName](#channelmapparsedesignname)
  - [ChannelMap.parseRow](#channelmapparserow)
  - [ChannelMap.pathText](#channelmappathtext)
  - [ChannelMap.pinName](#channelmappinname)
  - [ChannelMap.recordingRows](#channelmaprecordingrows)
  - [ChannelMap.resolve](#channelmapresolve)
  - [ChannelMap.resultStruct](#channelmapresultstruct)
  - [ChannelMap.sidecarFile](#channelmapsidecarfile)
  - [ChannelMap.siteKCoords](#channelmapsitekcoords)
  - [ChannelMap.sitesFromTemplate](#channelmapsitesfromtemplate)
  - [ChannelMap.sortTable](#channelmapsorttable)
  - [ChannelMap.summary](#channelmapsummary)
  - [ChannelMap.templates](#channelmaptemplates)
  - [ChannelMap.toText](#channelmaptotext)
  - [ChannelMap.trust](#channelmaptrust)
  - [ChannelMap.versionText](#channelmapversiontext)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `SidecarSchema` | = `"ephys-channel-map/1"` | Constant |  |
| `SidecarSuffix` | = `".chanmap.json"` | Constant |  |
| `Orientations` | = `["reference" "rotated"]` | Constant |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = ChannelMap()`](#channelmapchannelmap) | Probe site -&gt; package pin -&gt; headstage channel -&gt; recording row. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`t = canonicalToken(t)`](#channelmapcanonicaltoken) | One vendor token -&gt; its canonical form (missing if unknown). |
| [`c = cellClass(v)`](#channelmapcellclass) | "signal" \| "GND" \| "REF" \| "NC" \| "GUIDE" for each cell token. |
| [`pairs = defaultMates(upFaces, downFaces, orientation, downDevice)`](#channelmapdefaultmates) | Pair up faces with down faces of the same connector. |
| [`f = emptyFaces()`](#channelmapemptyfaces) | A 0x1 face struct array. |
| [`[probeFile, sidecar] = exportKS4(R, probeFile, opts)`](#channelmapexportks4) | Write the resolved chain as a Kilosort4 probe .json. |
| [`face = faceFromRows(rows, opts)`](#channelmapfacefromrows) | Rows of vendor notation -&gt; a face struct. |
| [`chain = fillChain(chain)`](#channelmapfillchain) | Defaults for the chain fields resolve reads. |
| [`p = kcoordsProblem(v)`](#channelmapkcoordsproblem) | "" when every value is a whole number from 0, else what is wrong. |
| [`face = makeFace(id, connector, gender, cells, oneWay, rotation)`](#channelmapmakeface) | The face struct (fields in one fixed order, so faces concatenate). |
| [`m = mappingStruct(R, opts)`](#channelmapmappingstruct) | The chain and its result as a saved-mapping JSON struct. |
| [`M = mate(up, down, orientation)`](#channelmapmate) | Which cell of DOWN each cell of UP touches. |
| [`p = mateProblems(M, opts)`](#channelmapmateproblems) | What is wrong with one mate, as a string column. |
| [`p = parseDesignName(name)`](#channelmapparsedesignname) | Template, shanks, sites per shank, pitch and shank spacing of a design name. |
| [`tokens = parseRow(txt, cols)`](#channelmapparserow) | One vendor row -&gt; a row of canonical cell tokens. |
| [`s = pathText(R, site)`](#channelmappathtext) | One site's way through the chain, as a line of text. |
| [`n = pinName(cells, r, c)`](#channelmappinname) | "top:17": the row's name and the pin's place along it. |
| [`rows = recordingRows(hw, channelNumbers, allHw)`](#channelmaprecordingrows) | 0-based recording row of each hardware channel. |
| [`R = resolve(chain)`](#channelmapresolve) | Follow every site of the chain to its recording row. |
| [`r = resultStruct(T)`](#channelmapresultstruct) | The per-site result as JSON lists. |
| [`f = sidecarFile(probeFile)`](#channelmapsidecarfile) | &lt;folder&gt;/&lt;name&gt;.chanmap.json next to &lt;folder&gt;/&lt;name&gt;.json. |
| [`[k, edited, problem] = siteKCoords(kcoords, shank, hasProbe)`](#channelmapsitekcoords) | Each site's Kilosort4 kcoords group: the chain's own, else its shank. |
| [`S = sitesFromTemplate(name, opts)`](#channelmapsitesfromtemplate) | Site geometry from a site-order template or generator. |
| [`[T, i] = sortTable(T, by)`](#channelmapsorttable) | Rows by site, recording row (NaN last) or shank then tip-up. |
| [`s = summary(chain)`](#channelmapsummary) | One line naming the chain: probe on package -&gt; headstages (mates); rows. |
| [`t = templates()`](#channelmaptemplates) | The NeuroNexus site-order templates (from the package maps). |
| [`txt = toText(T, opts)`](#channelmaptotext) | The result table as text for the clipboard or a file. |
| [`t = trust(chain)`](#channelmaptrust) | How far the chain can be believed. |
| [`t = versionText()`](#channelmapversiontext) | ephysVersion().Text, or "" when it cannot be read. |

#### Method details

##### ChannelMap.ChannelMap

```matlab
obj = ChannelMap()
```

Probe site -&gt; package pin -&gt; headstage channel -&gt; recording row.

Source: [pipeline/ChannelMap.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ChannelMap.m)

<details><summary>Help text</summary>

```text
  ChannelMap holds the GUI-free logic of the channel mapper as static
  methods. The hardware it works on (connectors, headstages, packages,
  probe designs, saved mappings) comes from a HardwareBank, the JSON files
  under pipeline/hardware; ChannelMapperApp is the window on top of both.

  Connector faces
    A face is a grid of cells describing a connector as seen looking into
    its mating face, drawn exactly as the vendor diagram shows it:
      "12"             a probe site number (package) or a 0-based hardware
                       channel, in%d on Intan (headstage)
      "GND"            ground (vendor G)
      "REF", "REF1".."REF4"   reference (vendor R, R1..R4)
      "PR"             probe-reference pin (NeuroNexus adaptors)
      "NC"             pin present, not connected
      "GUIDE"          guide post, no pin

  Mating (male and female faces of one connector family, R rows x N columns)
    reference   male (r, c) touches female (r, N+1-c)   (column mirror)
    rotated     male (r, c) touches female (R+1-r, c)   (turned 180 degrees)
  Both maps are involutions, so which face is "up" never matters.

  Channel numbering
    Hardware channel = the headstage cell + the headstage's ChannelOffset
    (0-based, as EphysReader.ChannelNumbers). Recording row = index of the
    hardware channel in the dataset's ChannelNumbers (0-based); without a
    dataset, the rank among all the chain's headstage channels ascending.
    Kilosort4's chanMap is the 0-based recording row of each site.

  Methods (all static)
    tokens = ChannelMap.parseRow(txt, cols)       one vendor row -> canonical tokens
    face   = ChannelMap.faceFromRows(rows, ...)   rows -> face struct
    M      = ChannelMap.mate(up, down, orientation)
    p      = ChannelMap.mateProblems(M, ...)
    pairs  = ChannelMap.defaultMates(upFaces, downFaces, orientation, downDevice)
    R      = ChannelMap.resolve(chain)            the whole chain, per site
    rows   = ChannelMap.recordingRows(hw, channelNumbers, allHw)
    txt    = ChannelMap.toText(T, ...)            TSV / CSV / Markdown / MATLAB
    s      = ChannelMap.pathText(R, site)
    [k, edited, problem] = ChannelMap.siteKCoords(kcoords, shank, hasProbe)
    [probeFile, sidecar] = ChannelMap.exportKS4(R, probeFile, ...)
    m      = ChannelMap.mappingStruct(R, ...)     the saved-mapping JSON struct
    S      = ChannelMap.sitesFromTemplate(name, ...)
    p      = ChannelMap.parseDesignName(name)
    t      = ChannelMap.trust(chain)              "verified" | "rule-derived" | "unverified"
    s      = ChannelMap.summary(chain)
    n      = ChannelMap.pinName(cells, r, c)

  The chain struct resolve takes
    chain.probe          probe entry (HardwareBank) or [] (no geometry)
    chain.package        package entry
    chain.adaptors       {} (adaptors are not supported yet)
    chain.headstages     struct array: Entry, ChannelOffset
    chain.mates          struct array: From "package:<face>",
                         To "headstage[i]:<face>", Orientation
    chain.channelNumbers [] or the dataset's 0-based ChannelNumbers in
                         recording order
    chain.rowsMode       "in-order" | "dataset" | "custom" (for the summary)
    chain.dataset        dataset name, when rowsMode is "dataset"
    chain.kcoords        [] (each site's kcoords is its shank) or one
                         Kilosort4 kcoords group per probe site, in the
                         design's site order

  See also HardwareBank, ChannelMapperApp, writeProbeMap.
```

</details>

##### ChannelMap.canonicalToken

```matlab
t = canonicalToken(t)
```

One vendor token -&gt; its canonical form (missing if unknown).

##### ChannelMap.cellClass

```matlab
c = cellClass(v)
```

"signal" \| "GND" \| "REF" \| "NC" \| "GUIDE" for each cell token.

##### ChannelMap.defaultMates

```matlab
pairs = defaultMates(upFaces, downFaces, orientation, downDevice)
```

Pair up faces with down faces of the same connector.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `upFaces` | `struct` | *(required)* |  |
| `downFaces` | `struct` | *(required)* |  |
| `orientation` | `(1,1) string` | `"reference"` |  |
| `downDevice` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  PAIRS = ChannelMap.defaultMates(UP, DOWN, ORIENTATION, DEVICE)
  returns an n x 2 [upIndex downIndex] list. Each up face, in
  order, takes the first unused down face of its connector.
  Rotated turns each device (DEVICE(k) = the device of DOWN(k);
  default all one) around, so a two-connector package on a
  two-connector headstage pairs top with bottom and bottom with
  top; separate headstages keep their order.
```

</details>

##### ChannelMap.emptyFaces

```matlab
f = emptyFaces()
```

A 0x1 face struct array.

##### ChannelMap.exportKS4

```matlab
[probeFile, sidecar] = exportKS4(R, probeFile, opts)
```

Write the resolved chain as a Kilosort4 probe .json.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |
| `probeFile` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `DropUnmapped` | `(1,1) logical` | `true` |  |
| `NChan` | `(1,1) double` | `NaN` |  |
| `Notes` | `(1,1) string` | `""` |  |
| `Sidecar` | `(1,1) logical` | `true` |  |
| `Mapping` |  | `[]` |  |

<details><summary>Help text</summary>

```text
  [PROBEFILE, SIDECAR] = ChannelMap.exportKS4(R, PROBEFILE, ...)
  writes chanMap = RecordingRow0, xc = X, yc = Y, kcoords =
  KCoord (the shank unless the chain sets kcoords), n_chan =
  max(sites, max(chanMap)+1, R.NChan, NChan) and notes (the
  chain summary and its trust) through writeProbeMap, plus the
  sidecar <probe>.chanmap.json that records the chain.
  Options
    DropUnmapped  true (default): sites without a recording row
                  are left out and named in the notes; false:
                  error ChannelMap:Unmapped
    NChan         the recording's channel count (NaN = R.NChan)
    Notes         text added to the notes
    Sidecar       write the sidecar (default true)
    Mapping       the mapping struct for the sidecar (default
                  ChannelMap.mappingStruct(R))
  Errors ChannelMap:NoGeometry (no probe design),
  ChannelMap:Unmapped, ChannelMap:DuplicateRows.
```

</details>

##### ChannelMap.faceFromRows

```matlab
face = faceFromRows(rows, opts)
```

Rows of vendor notation -&gt; a face struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `rows` | `string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Id` | `(1,1) string` | `"main"` |  |
| `Gender` | `(1,1) string` | `""` |  |
| `Connector` | `(1,1) string` | `""` |  |
| `Size` | `double` | `[]` |  |
| `Guides` | `(:,2) double` | `zeros(0, 2)` |  |
| `OneWay` | `(1,1) logical` | `false` |  |
| `Rotation` | `(1,1) double` | `0` |  |

<details><summary>Help text</summary>

```text
  FACE = ChannelMap.faceFromRows(ROWS, Id=, Gender=, Connector=,
  Size=[R C], Guides=[r c; ...], OneWay=) parses each row with
  parseRow. With Size, the face must have R rows of C cells; a
  row that leaves out its guide posts (C minus the guides on
  that row) gets GUIDE cells put back where Guides says.
  FACE has fields Id, Connector, Gender, Text (canonical rows),
  Cells (R x C string), OneWay, Rotation.
```

</details>

##### ChannelMap.fillChain

```matlab
chain = fillChain(chain)
```

Defaults for the chain fields resolve reads.

##### ChannelMap.kcoordsProblem

```matlab
p = kcoordsProblem(v)
```

"" when every value is a whole number from 0, else what is wrong.

##### ChannelMap.makeFace

```matlab
face = makeFace(id, connector, gender, cells, oneWay, rotation)
```

The face struct (fields in one fixed order, so faces concatenate).

##### ChannelMap.mappingStruct

```matlab
m = mappingStruct(R, opts)
```

The chain and its result as a saved-mapping JSON struct.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `R` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Name` | `(1,1) string` | `""` |  |
| `Notes` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  M = ChannelMap.mappingStruct(R, Name=, Notes=) is what
  HardwareBank.saveEntry writes to hardware/mappings/<Name>.json
  and what the export's sidecar carries under "mapping".
```

</details>

##### ChannelMap.mate

```matlab
M = mate(up, down, orientation)
```

Which cell of DOWN each cell of UP touches.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `up` | `(1,1) struct` | *(required)* |  |
| `down` | `(1,1) struct` | *(required)* |  |
| `orientation` | `(1,1) string` | `"reference"` | `mustBeMember(orientation, ["reference" "rotated"])` |

<details><summary>Help text</summary>

```text
  M = ChannelMap.mate(UP, DOWN, ORIENTATION) returns a table with
  one row per UP cell (row-major): UpRow UpCol UpValue DownRow
  DownCol DownValue. Errors ChannelMap:FamilyMismatch (different
  connectors), ChannelMap:SizeMismatch, ChannelMap:GenderMismatch
  (two males or two females).
```

</details>

##### ChannelMap.mateProblems

```matlab
p = mateProblems(M, opts)
```

What is wrong with one mate, as a string column.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `M` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `OneWay` | `(1,1) logical` | `false` |  |
| `Orientation` | `(1,1) string` | `"reference"` |  |
| `Label` | `(1,1) string` | `""` |  |
| `UpCells` | `string` | `strings(0, 0)` |  |
| `DownCells` | `string` | `strings(0, 0)` |  |

<details><summary>Help text</summary>

```text
  P = ChannelMap.mateProblems(M, OneWay=, Orientation=, Label=,
  UpCells=, DownCells=) lists a guide post meeting a pin, GND
  meeting anything but GND, a reference meeting anything but a
  reference, and a rotated mate of a connector that fits one way
  only. A pin meeting NC is not a problem here (resolve flags
  the site). UpCells / DownCells (the faces' cells) name pins as
  "top:17" instead of "(1,18)".
```

</details>

##### ChannelMap.parseDesignName

```matlab
p = parseDesignName(name)
```

Template, shanks, sites per shank, pitch and shank spacing of a design name.

<details><summary>Help text</summary>

```text
  P = ChannelMap.parseDesignName("A4x8-5mm-50-200-177") returns
  Template "A4x8", Shanks 4, PerShank 8, Pitch 50,
  ShankSpacing 200. The numbers after "<length>mm-" are the
  pitch, the shank spacing when there is more than one shank,
  and the site area. Missing parts are "" / NaN.
```

</details>

##### ChannelMap.parseRow

```matlab
tokens = parseRow(txt, cols)
```

One vendor row -&gt; a row of canonical cell tokens.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `txt` | `(1,1) string` | *(required)* |  |
| `cols` | `(1,1) double` | `NaN` |  |

<details><summary>Help text</summary>

```text
  TOKENS = ChannelMap.parseRow("R1 18 27 ... G", 20) splits on
  white space, commas, semicolons or bars and canonicalises each
  token: a number stays a number ("09" -> "9", "in12" -> "12"),
  G -> GND, R -> REF, R1..R4 -> REF1..REF4, - x . NC -> NC,
  o () GUIDE -> GUIDE. COLS (NaN = any) is the expected count.
  Errors with ChannelMap:BadRow on a wrong count or an unknown
  token.
```

</details>

##### ChannelMap.pathText

```matlab
s = pathText(R, site)
```

One site's way through the chain, as a line of text.

<details><summary>Help text</summary>

```text
  "Site 18 -> H32 top:2 -> RHD2132-32ch top:17 -> in8 -> hardware 8
  -> row 9 (1-based) / 8 (0-based)", with arrows. A device with
  several connectors names the connector after the pin
  ("H64LP bottom:10 (top)"), several headstages their number
  ("RHD2132-32ch #2 top:17").
```

</details>

##### ChannelMap.pinName

```matlab
n = pinName(cells, r, c)
```

"top:17": the row's name and the pin's place along it.

<details><summary>Help text</summary>

```text
  Rows of a two-row face are "top" and "bottom" (as drawn), of a
  one-row face "row", otherwise "r3". Pins are counted from the
  left of the drawing, guide posts left out; a guide post is
  "top:guide".
```

</details>

##### ChannelMap.recordingRows

```matlab
rows = recordingRows(hw, channelNumbers, allHw)
```

0-based recording row of each hardware channel.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `hw` | `double` | *(required)* |  |
| `channelNumbers` | `double` | `[]` |  |
| `allHw` | `double` | `[]` |  |

<details><summary>Help text</summary>

```text
  ROWS = ChannelMap.recordingRows(HW, CHANNELNUMBERS) is the index
  of each HW in CHANNELNUMBERS minus one, NaN when absent. With
  CHANNELNUMBERS empty, ROWS is the rank of HW among ALLHW (all
  the chain's headstage channels) ascending: the headstages'
  channels recorded in order.
```

</details>

##### ChannelMap.resolve

```matlab
R = resolve(chain)
```

Follow every site of the chain to its recording row.

<details><summary>Help text</summary>

```text
  R = ChannelMap.resolve(CHAIN) returns a struct:
    Table     one row per site: Site Shank KCoord X Y
              PackageConnector PackagePin HeadstageConnector
              HeadstagePin HeadstageChannel HardwareChannel
              RecordingRow0 RecordingRow1 Flag. KCoord is the
              site's Kilosort4 kcoords group (chain.kcoords, else
              its shank). A site that does not reach a
              recorded channel has NaN rows and a Flag ("GND",
              "REF", "NC", "guide", "unmated", "not on package",
              "not recorded").
    KCoordsEdited  true when KCoord comes from chain.kcoords
    Path      per site: Site, PkgFace, PkgCell [r c], Mate,
              HsIndex, HsFace, HsCell [r c]
    Mates     per mate: From, To, Orientation, PkgFace, HsIndex,
              HsFace, Map (see mate), Problems
    Problems  string column (empty = fine)
    NChan     recorded channels (the dataset's, or the chain's
              headstage channels)
    AllHardware  every hardware channel of the chain's headstages
    Trust, Summary, Chain
```

</details>

##### ChannelMap.resultStruct

```matlab
r = resultStruct(T)
```

The per-site result as JSON lists.

##### ChannelMap.sidecarFile

```matlab
f = sidecarFile(probeFile)
```

&lt;folder&gt;/&lt;name&gt;.chanmap.json next to &lt;folder&gt;/&lt;name&gt;.json.

##### ChannelMap.siteKCoords

```matlab
[k, edited, problem] = siteKCoords(kcoords, shank, hasProbe)
```

Each site's Kilosort4 kcoords group: the chain's own, else its shank.

<details><summary>Help text</summary>

```text
  [K, EDITED, PROBLEM] = ChannelMap.siteKCoords(KCOORDS, SHANK,
  HASPROBE). KCOORDS is the chain's per-site list ([] = the
  shanks). EDITED is true when K comes from KCOORDS. A list that
  does not fit (another site count, or not whole numbers from
  0) is not used, and PROBLEM says so (a string column, empty
  when it fits). Without a probe design K is NaN.
```

</details>

##### ChannelMap.sitesFromTemplate

```matlab
S = sitesFromTemplate(name, opts)
```

Site geometry from a site-order template or generator.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Pitch` | `(1,1) double` | `NaN` |  |
| `ShankSpacing` | `(1,1) double` | `NaN` |  |
| `ColumnSpacing` | `(1,1) double` | `NaN` |  |
| `N` | `(1,1) double` | `16` |  |
| `Shanks` | `(1,1) double` | `NaN` |  |
| `Columns` | `(1,1) double` | `2` |  |
| `PerColumn` | `(1,1) double` | `8` |  |
| `Stagger` | `(1,1) logical` | `false` |  |
| `Tetrodes` | `(1,1) double` | `1` |  |
| `Radius` | `(1,1) double` | `12.5` |  |

<details><summary>Help text</summary>

```text
  S = ChannelMap.sitesFromTemplate(NAME, ...) returns a table Site
  X Y Shank (um; y grows away from the tip). NAME is
    a NeuroNexus design ("A1x32-6mm-50-177") or template
      ("A1x32", "A4x8", "A1x32-Poly3", "Buzsaki32", ...; see
      ChannelMap.templates): the pitch and shank spacing default
      to the numbers in the design name
    "linear"        N sites from the tip up (Shanks of them)
    "multi_column"  Columns x PerColumn, column by column
                    (Stagger offsets every other column by half
                    a pitch)
    "tetrode"       Tetrodes per shank, four sites each
  Options: Pitch, ShankSpacing, ColumnSpacing (default the
  pitch), N, Shanks, Columns, PerColumn, Stagger, Tetrodes,
  Radius.
```

</details>

##### ChannelMap.sortTable

```matlab
[T, i] = sortTable(T, by)
```

Rows by site, recording row (NaN last) or shank then tip-up.

<details><summary>Help text</summary>

```text
  [T, I] = ChannelMap.sortTable(T, BY) also returns the order I.
```

</details>

##### ChannelMap.summary

```matlab
s = summary(chain)
```

One line naming the chain: probe on package -&gt; headstages (mates); rows.

##### ChannelMap.templates

```matlab
t = templates()
```

The NeuroNexus site-order templates (from the package maps).

<details><summary>Help text</summary>

```text
  Struct array: Name, Kind ("column" | "poly2" | "poly3" |
  "buzsaki" | "tetrode"), Shanks, PerShank, Order (per shank,
  from the tip up, for "column"; the column orders otherwise).
```

</details>

##### ChannelMap.toText

```matlab
txt = toText(T, opts)
```

The result table as text for the clipboard or a file.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `T` | `table` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Format` | `(1,1) string` | `"tsv"` | `mustBeMember(opts.Format, ["tsv" "csv" "markdown" "matlab"])` |
| `SortBy` | `(1,1) string` | `"site"` | `mustBeMember(opts.SortBy, ["site" "channel" "depth"])` |
| `Columns` | `string` | `string(T.Properties.VariableNames)` |  |

<details><summary>Help text</summary>

```text
  TXT = ChannelMap.toText(T, Format=, SortBy=, Columns=)
    Format  "tsv" (default; pastes into Excel) | "csv" |
            "markdown" | "matlab" (site, chanMap and kcoords
            vectors)
    SortBy  "site" (default) | "channel" (recording row) |
            "depth" (shank, then from the tip up)
  NaN is written as an empty cell ("NaN" in "matlab").
```

</details>

##### ChannelMap.trust

```matlab
t = trust(chain)
```

How far the chain can be believed.

<details><summary>Help text</summary>

```text
  "verified"      one headstage the package lists under
                  verifiedHeadstages, every mate reference and
                  face to same-named face (checked against a
                  recording or probeinterface)
  "rule-derived"  every mate in the reference orientation
  "unverified"    a rotated mate or an adaptor
```

</details>

##### ChannelMap.versionText

```matlab
t = versionText()
```

ephysVersion().Text, or "" when it cannot be read.
