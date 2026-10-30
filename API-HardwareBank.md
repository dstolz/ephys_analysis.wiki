`HardwareBank` reads the channel mapper's hardware definitions: one JSON file per connector family, headstage, probe package, probe design and saved mapping, under [`pipeline/hardware`](https://github.com/dstolz/ephys_analysis/tree/main/pipeline/hardware) (or another folder). Every file carries `"schema": "ephys-hardware/1"` and its `"kind"`, which must match its folder; `HardwareBank` normalizes each into one struct per entry, lists what is wrong with an entry (`Problems`), and saves new or edited entries (`saveEntry`). [`ChannelMapperApp`](API-ChannelMapperApp) and [`ChannelMap`](API-ChannelMap) work from it. The schemas are in [pipeline/hardware/README.md](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/hardware/README.md), and the folder layout in [File formats](File-Formats#hardware-bank-pipelinehardware).

```matlab
bank = HardwareBank();                         % pipeline/hardware
E = bank.list("headstage", Channels=32);       % entries of a kind
e = bank.get("neuronexus/H32");                % HardwareBank:NotFound when missing
```

**Source:** [`pipeline/HardwareBank.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/HardwareBank.m).

## Reference

**Kind:** handle class (inherits `handle`) &nbsp;·&nbsp; **Source:** [pipeline/HardwareBank.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/HardwareBank.m)

<!-- toc -->
**Contents**

- [Properties](#properties)
- [Constructor](#constructor)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [Method details](#method-details)
  - [HardwareBank.HardwareBank](#hardwarebankhardwarebank)
  - [HardwareBank.chainFromMapping](#hardwarebankchainfrommapping)
  - [HardwareBank.channelCounts](#hardwarebankchannelcounts)
  - [HardwareBank.defaultFolder](#hardwarebankdefaultfolder)
  - [HardwareBank.emptyEntry](#hardwarebankemptyentry)
  - [HardwareBank.emptyMapping](#hardwarebankemptymapping)
  - [HardwareBank.encode](#hardwarebankencode)
  - [HardwareBank.entryFile](#hardwarebankentryfile)
  - [HardwareBank.entryId](#hardwarebankentryid)
  - [HardwareBank.get](#hardwarebankget)
  - [HardwareBank.has](#hardwarebankhas)
  - [HardwareBank.kindFolder](#hardwarebankkindfolder)
  - [HardwareBank.list](#hardwarebanklist)
  - [HardwareBank.manufacturers](#hardwarebankmanufacturers)
  - [HardwareBank.normalize](#hardwarebanknormalize)
  - [HardwareBank.numList](#hardwarebanknumlist)
  - [HardwareBank.problems](#hardwarebankproblems)
  - [HardwareBank.reload](#hardwarebankreload)
  - [HardwareBank.safeName](#hardwarebanksafename)
  - [HardwareBank.saveEntry](#hardwarebanksaveentry)
  - [HardwareBank.stringList](#hardwarebankstringlist)
  - [HardwareBank.structList](#hardwarebankstructlist)

<!-- /toc -->

#### Properties

| Property | Type / default | Attributes | Description |
| --- | --- | --- | --- |
| `Schema` | = `"ephys-hardware/1"` | Constant |  |
| `Kinds` | = `["connector" "headstage" "package" "adaptor" "probe" "mapping"]` | Constant |  |
| `KindFolders` | = `["connectors" "headstages" "packages" "adaptors" "probes" "mappings"]` | Constant |  |
| `Folder` | `(1,1) string` = `""` |  |  |
| `Entries` | `struct` = `HardwareBank.emptyEntry()` |  |  |

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = HardwareBank(folder)`](#hardwarebankhardwarebank) | The channel mapper's hardware definitions, read from JSON files. |

#### Public methods

| Method | Description |
| --- | --- |
| [`chain = chainFromMapping(obj, m)`](#hardwarebankchainfrommapping) | A saved mapping (entry or its Mapping struct) -&gt; ChannelMap chain. |
| [`n = channelCounts(obj, kind, manufacturer)`](#hardwarebankchannelcounts) | The channel counts of one kind's entries ("" = any manufacturer). |
| [`file = entryFile(obj, e)`](#hardwarebankentryfile) | Where an entry is (or would be) stored. |
| [`e = get(obj, id)`](#hardwarebankget) | The entry with this id (error HardwareBank:NotFound). |
| [`tf = has(obj, id)`](#hardwarebankhas) | True when the bank has an entry with this id. |
| [`E = list(obj, kind, opts)`](#hardwarebanklist) | Entries of one kind, sorted by manufacturer, channels and name. |
| [`m = manufacturers(obj, kind)`](#hardwarebankmanufacturers) | The manufacturers of one kind's entries, sorted. |
| [`reload(obj)`](#hardwarebankreload) | Read every entry of the bank folder again. |
| [`file = saveEntry(obj, e, opts)`](#hardwarebanksaveentry) | Write an entry to &lt;Folder&gt;/&lt;kind folder&gt;/&lt;manufacturer&gt;/&lt;name&gt;.json. |

#### Static methods

| Method | Description |
| --- | --- |
| [`f = defaultFolder()`](#hardwarebankdefaultfolder) | pipeline/hardware. |
| [`e = emptyEntry()`](#hardwarebankemptyentry) | A normalized entry with every field at its default. |
| [`m = emptyMapping()`](#hardwarebankemptymapping) | A normalized mapping with nothing in it. |
| [`s = encode(e)`](#hardwarebankencode) | A normalized entry -&gt; the struct written to its JSON file. |
| [`id = entryId(kind, manufacturer, name)`](#hardwarebankentryid) | "&lt;manufacturer&gt;/&lt;name&gt;", or the name for connectors and mappings. |
| [`f = kindFolder(kind)`](#hardwarebankkindfolder) | "headstage" -&gt; "headstages". |
| [`e = normalize(raw, file)`](#hardwarebanknormalize) | A decoded JSON struct -&gt; a normalized entry. |
| [`v = numList(v)`](#hardwarebanknumlist) | Any decoded JSON list of numbers -&gt; a double column (null -&gt; NaN). |
| [`p = problems(e, connectors)`](#hardwarebankproblems) | What is wrong with a normalized entry, as a string column. |
| [`n = safeName(n)`](#hardwarebanksafename) | File-safe name, as ProbeDesignerApp does (no .json ending). |
| [`v = stringList(v)`](#hardwarebankstringlist) | Any decoded JSON list of strings -&gt; a string column. |
| [`s = structList(v)`](#hardwarebankstructlist) | Decoded JSON objects (struct array, or a cell of structs with different fields) -&gt; a struct column. |

#### Method details

##### HardwareBank.HardwareBank

```matlab
obj = HardwareBank(folder)
```

The channel mapper's hardware definitions, read from JSON files.

Source: [pipeline/HardwareBank.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/HardwareBank.m)

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `folder` | `(1,1) string` | `HardwareBank.defaultFolder()` |  |

<details><summary>Help text</summary>

```text
  BANK = HardwareBank() reads every entry under pipeline/hardware;
  HardwareBank(FOLDER) reads another bank. The folder is laid out as
    connectors/<name>.json                  connector families (grid, guide posts)
    headstages/<manufacturer>/<name>.json   headstage faces (0-based channels)
    packages/<manufacturer>/<name>.json     probe package faces (site numbers)
    adaptors/<manufacturer>/<name>.json     (reserved: adaptors are not supported yet)
    probes/<manufacturer>/<name>.json       probe designs (site geometry)
    mappings/<name>.json                    saved chains (ChannelMapperApp)
  Every file carries "schema": "ephys-hardware/1" and its "kind", which
  must match its folder; see pipeline/hardware/README.md for the schemas.

  Entries holds one normalized struct per file (the same fields for every
  kind): Id ("neuronexus/H32"; a connector's or mapping's Id is its name),
  Kind, Manufacturer, Name, Channels, Model, Notes, Source, File, View,
  ChannelLabel, HardwareChannels, Faces (see ChannelMap.faceFromRows),
  VerifiedHeadstages, Family, Rows, Cols, Guides, OneWay, PitchMm, Shanks,
  Sites, X, Y, Shank, DefaultPackage, Template, PitchUm, GeometrySource,
  Mapping, Problems (string column; empty = usable).

  Methods
    reload                          read the folder again
    E = list(kind, Channels=, Manufacturer=)   entries of a kind, sorted
    m = manufacturers(kind)         n = channelCounts(kind, manufacturer)
    e = get(id)                     error HardwareBank:NotFound
    tf = has(id)
    file = saveEntry(e, Overwrite=) write an entry (normalized or raw JSON struct)
    chain = chainFromMapping(m)     a saved mapping -> ChannelMap chain
  Static: normalize, problems, encode, defaultFolder, stringList, numList,
  structList, entryId, kindFolder, emptyEntry.

  See also ChannelMap, ChannelMapperApp.
```

</details>

##### HardwareBank.chainFromMapping

```matlab
chain = chainFromMapping(obj, m)
```

A saved mapping (entry or its Mapping struct) -&gt; ChannelMap chain.

<details><summary>Help text</summary>

```text
  Errors HardwareBank:NotFound when a device it names is not in
  the bank.
```

</details>

##### HardwareBank.channelCounts

```matlab
n = channelCounts(obj, kind, manufacturer)
```

The channel counts of one kind's entries ("" = any manufacturer).

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `kind` | `(1,1) string` | *(required)* |  |
| `manufacturer` | `(1,1) string` | `""` |  |

##### HardwareBank.defaultFolder

```matlab
f = defaultFolder()
```

pipeline/hardware.

##### HardwareBank.emptyEntry

```matlab
e = emptyEntry()
```

A normalized entry with every field at its default.

##### HardwareBank.emptyMapping

```matlab
m = emptyMapping()
```

A normalized mapping with nothing in it.

##### HardwareBank.encode

```matlab
s = encode(e)
```

A normalized entry -&gt; the struct written to its JSON file.

<details><summary>Help text</summary>

```text
  Lists are cells, so a list of one encodes as a list.
```

</details>

##### HardwareBank.entryFile

```matlab
file = entryFile(obj, e)
```

Where an entry is (or would be) stored.

##### HardwareBank.entryId

```matlab
id = entryId(kind, manufacturer, name)
```

"&lt;manufacturer&gt;/&lt;name&gt;", or the name for connectors and mappings.

##### HardwareBank.get

```matlab
e = get(obj, id)
```

The entry with this id (error HardwareBank:NotFound).

##### HardwareBank.has

```matlab
tf = has(obj, id)
```

True when the bank has an entry with this id.

##### HardwareBank.kindFolder

```matlab
f = kindFolder(kind)
```

"headstage" -&gt; "headstages".

##### HardwareBank.list

```matlab
E = list(obj, kind, opts)
```

Entries of one kind, sorted by manufacturer, channels and name.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `kind` | `(1,1) string` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Channels` | `(1,1) double` | `NaN` |  |
| `Manufacturer` | `(1,1) string` | `""` |  |

##### HardwareBank.manufacturers

```matlab
m = manufacturers(obj, kind)
```

The manufacturers of one kind's entries, sorted.

##### HardwareBank.normalize

```matlab
e = normalize(raw, file)
```

A decoded JSON struct -&gt; a normalized entry.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `raw` |  | *(required)* |  |
| `file` | `(1,1) string` | `""` |  |

<details><summary>Help text</summary>

```text
  Restores the shapes jsondecode changes (a one-element list
  comes back as a scalar, a list of one string as a char row,
  null as [], objects with different fields as a cell). A face
  that does not parse is left out and named in Problems.
```

</details>

##### HardwareBank.numList

```matlab
v = numList(v)
```

Any decoded JSON list of numbers -&gt; a double column (null -&gt; NaN).

##### HardwareBank.problems

```matlab
p = problems(e, connectors)
```

What is wrong with a normalized entry, as a string column.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `e` | `(1,1) struct` | *(required)* |  |
| `connectors` | `struct` | `struct([])` |  |

<details><summary>Help text</summary>

```text
  CONNECTORS (connector entries) lets faces be checked against
  their connector's grid and guide posts.
```

</details>

##### HardwareBank.reload

```matlab
reload(obj)
```

Read every entry of the bank folder again.

##### HardwareBank.safeName

```matlab
n = safeName(n)
```

File-safe name, as ProbeDesignerApp does (no .json ending).

##### HardwareBank.saveEntry

```matlab
file = saveEntry(obj, e, opts)
```

Write an entry to &lt;Folder&gt;/&lt;kind folder&gt;/&lt;manufacturer&gt;/&lt;name&gt;.json.

| Argument | Type | Default | Notes |
| --- | --- | --- | --- |
| `e` | `(1,1) struct` | *(required)* |  |

| Name-value option | Type | Default | Notes |
| --- | --- | --- | --- |
| `Overwrite` | `(1,1) logical` | `false` |  |

<details><summary>Help text</summary>

```text
  FILE = BANK.saveEntry(E) takes a normalized entry or a raw JSON
  struct (lowercase fields, as in the files), checks it
  (HardwareBank:Invalid, with the problems), refuses to replace
  a file unless Overwrite=true (HardwareBank:Exists), writes it
  atomically and reloads the bank. The name is made file-safe.
```

</details>

##### HardwareBank.stringList

```matlab
v = stringList(v)
```

Any decoded JSON list of strings -&gt; a string column.

##### HardwareBank.structList

```matlab
s = structList(v)
```

Decoded JSON objects (struct array, or a cell of structs with different fields) -&gt; a struct column.
