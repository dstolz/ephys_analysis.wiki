`ManifestText` reads values out of a decoded dataset manifest (`<Name>_manifest.json`, [schema](File-Formats#dataset-manifest)) and puts them in words, the way the [manifest viewer](API-ManifestViewerApp)'s Summary and the manifest's flow chart ([`PipelineDiagram.manifest`](API-PipelineDiagram)) show them. It is a static class that never touches the disk. A field that is missing, or of the wrong type, gives the default you pass, so a script that reads many manifests (some edited by hand, some written by an older version) needs no check of its own for each field.

```matlab
m = readJsonFile(ds.manifestFile());                                   % the decoded manifest
probe = ManifestText.text(ManifestText.field(m, "probe.file", ""))     % "" when there is no probe
fs = ManifestText.number(ManifestText.field(m, "metadata.fs", NaN))    % NaN when it is not there
ManifestText.value(ManifestText.field(m, "tags", []))                  % "[pilot, shared]"
ManifestText.reference(ManifestText.field(m, "processing.spikes.reference", struct()))
                                                                       % "CAR over channels 1-32"
[txt, level, why] = ManifestText.sortReference(ManifestText.field(m, "processing.sorting", struct()));
                                                                       % level "warn" when referenced twice
```

**Source:** [`pipeline/ManifestText.m`](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ManifestText.m)

## Reference

**Kind:** value class &nbsp;·&nbsp; **Source:** [pipeline/ManifestText.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ManifestText.m)

<!-- toc -->
**Contents**

- [Constructor](#constructor)
- [Static methods](#static-methods)
- [Method details](#method-details)
  - [ManifestText.ManifestText](#manifesttextmanifesttext)
  - [ManifestText.field](#manifesttextfield)
  - [ManifestText.localReference](#manifesttextlocalreference)
  - [ManifestText.number](#manifesttextnumber)
  - [ManifestText.reference](#manifesttextreference)
  - [ManifestText.sortReference](#manifesttextsortreference)
  - [ManifestText.text](#manifesttexttext)
  - [ManifestText.value](#manifesttextvalue)

<!-- /toc -->

#### Constructor

| Method | Description |
| --- | --- |
| [`obj = ManifestText()`](#manifesttextmanifesttext) | Read a decoded &lt;Name&gt;_manifest.json and put its values in words. *(no explicit constructor)* |

#### Static methods

| Method | Description |
| --- | --- |
| [`v = field(s, path, default)`](#manifesttextfield) | Field at a dotted path, or DEFAULT when any level is missing. |
| [`s = localReference(groups)`](#manifesttextlocalreference) | A record's local reference in words: "local reference: 17 from 1-16; 40 from 33-48" |
| [`x = number(v)`](#manifesttextnumber) | A manifest number as a double (NaN for null / non-numeric). |
| [`s = reference(ref)`](#manifesttextreference) | A processing record's common reference in words: the local |
| [`[s, level, check] = sortReference(r)`](#manifesttextsortreference) | The reference a sort saw: the .bin's, and the sorter's own on |
| [`s = text(v)`](#manifesttexttext) | A manifest string field as a string ("" for null / non-text). |
| [`s = value(v)`](#manifesttextvalue) | Any decoded value as one line: a list in brackets, a long array as its size. |

#### Method details

##### ManifestText.ManifestText

```matlab
obj = ManifestText()
```

Read a decoded &lt;Name&gt;_manifest.json and put its values in words.

Source: [pipeline/ManifestText.m](https://github.com/dstolz/ephys_analysis/blob/main/pipeline/ManifestText.m)

<details><summary>Help text</summary>

```text
  What the manifest's readers share: ManifestViewerApp's Summary and
  PipelineDiagram.manifest show a value the same way. None of it touches
  the disk, and a field that is missing or of the wrong type gives the
  default, so a hand-edited or older manifest still reads.

    ManifestText.field(S, "a.b", DEFAULT)  field at a dotted path, else DEFAULT
    ManifestText.text(V)                   a text field as a string ("" for null / non-text)
    ManifestText.number(V)                 a number as a double (NaN for null / non-numeric)
    ManifestText.value(V)                  any value as one line of text
    ManifestText.reference(REF)            a record's common reference in words
    ManifestText.localReference(GROUPS)    a record's local reference in words
    ManifestText.sortReference(R)          the reference a sort saw, in words, and any warning

  See also ManifestViewerApp, PipelineDiagram.manifest, EphysDataset.writeManifest.
```

</details>

##### ManifestText.field

```matlab
v = field(s, path, default)
```

Field at a dotted path, or DEFAULT when any level is missing.

##### ManifestText.localReference

```matlab
s = localReference(groups)
```

A record's local reference in words: "local reference: 17 from 1-16; 40 from 33-48"

<details><summary>Help text</summary>

```text
  ("" for none). GROUPS as the manifest holds them
  (EphysDataset.localReferenceRecord: reference, channels as a
  compact list), a struct array or a cell array of structs.
```

</details>

##### ManifestText.number

```matlab
x = number(v)
```

A manifest number as a double (NaN for null / non-numeric).

##### ManifestText.reference

```matlab
s = reference(ref)
```

A processing record's common reference in words: the local

<details><summary>Help text</summary>

```text
  reference subtracted first (localReference), the mode, the
  channels it was taken over (with an older record's weighted
  CAR, its order and Q), and the derived signals it was
  subtracted from.
```

</details>

##### ManifestText.sortReference

```matlab
[s, level, check] = sortReference(r)
```

The reference a sort saw: the .bin's, and the sorter's own on

<details><summary>Help text</summary>

```text
  top of it (Kilosort4's do_CAR). Both is a warning, as is a .bin whose
  is unknown. LEVEL is "" or "warn", CHECK says why.
```

</details>

##### ManifestText.text

```matlab
s = text(v)
```

A manifest string field as a string ("" for null / non-text).

##### ManifestText.value

```matlab
s = value(v)
```

Any decoded value as one line: a list in brackets, a long array as its size.
