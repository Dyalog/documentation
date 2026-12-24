---
search:
  boost: 2
---

# <span>Component File Properties</span> `R←X ⎕FPROPS Y`{{key}}

This function reports or sets the properties of a component file. `⎕FPROPS` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 1 to report properties, and 8192 to set them.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'SEUJCZ' ⎕FPROPS 1
64 0 1 1 1 0
```

## Left Argument

`X` names the properties to report or set:

|`X`|Effect|
|---|------|
|A character scalar or vector of identifiers|Reports the properties|
|A two-element vector of an identifier and a value|Sets the property to the value|
|A vector of two-element vectors of an identifier and a value|Sets each property to its value|

The identifiers are uppercase letters:

|Identifier|Property|Values|
|----------|--------|------|
|`S`|Span, which cannot be set|`32` for a small-span file, or `64` for a large-span file|
|`E`|Byte order, which cannot be set|`0` for little-endian, or `1` for big-endian|
|`U`|[Unicode](#unicode)|`0` or `1`|
|`J`|[Journaling level](#journaling)|`0`, `1`, `2`, or `3`|
|`C`|[Checksums](#checksums)|`0` or `1`|
|`Z`|[Compression](#compression)|`0` or `1`|

!!! Hint "Hints and Recommendations"
    Each identifier is the first letter of its property: `S` for span, `E` for endianness (the byte order), `U` for Unicode, `J` for journaling, `C` for checksums, and `Z` for zipping (compression).

Small-span files are read-only, and [`⎕FCOPY`](fcopy.md) can convert them to large-span files. The [variant options](fcreate.md#variant-options) of [`⎕FCREATE`](fcreate.md) set the properties of a new file, and give their defaults.

The `U`, `J`, and `C` properties can be set only when the file is tied exclusively, with [`⎕FTIE`](ftie.md), and `DOMAIN ERROR` is signalled otherwise. If any of the properties cannot be set, none of them is set.

<h3 class="example">Example</h3>

```apl
      ('J' 3)('Z' 1) ⎕FPROPS 1
1 0
      'JZ' ⎕FPROPS 1
3 1
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If the file is tied for reading only, setting a property signals `FILE ACCESS ERROR`, as the [`Mode`](ftie.md#variant-option-mode) variant option of [`⎕FTIE`](ftie.md) describes.

## Result

`R` is the values of the properties that `X` names, in the same order. If `X` sets properties, `R` is their values before they were set. `R` is a scalar if `X` is a character scalar or a single pair of an identifier and a value, and a vector otherwise.

<h3 class="example">Example</h3>

```apl
      'Z' 0 ⎕FPROPS 1
1
      'Z' ⎕FPROPS 1
0
```

## Journaling

The journaling level protects the file against damage when the APL process or the operating system ends abnormally during an update:

|Level|Protection|
|-----|----------|
|`0`|None|
|`1`|An update that the APL process did not complete is rolled forward or back when the file is next tied. After a failure of the operating system, the file can be damaged. If the file has checksums, [`⎕FCHK`](fchk.md) can repair it, but some components might be restored to an earlier state, or not recovered.|
|`2`|As level 1, and after a failure of the operating system, `⎕FCHK` can repair the file without losing components, by rolling back an update that was not complete. Tying and updating the file before repairing it can make it impossible to repair.|
|`3`|As level 2, except that an update that was not complete is rolled back when the file is next tied, without a repair.|

Higher levels make updates slower. Only level 1 is permitted without checksums. This means that `DOMAIN ERROR` is signalled by setting `J` to another level while `C` is `0`, and by setting `C` to `0` while `J` is another level.

## Checksums

If `C` is `1`, each component is written with a checksum, which [`⎕FCHK`](fchk.md) uses to find damaged components and repair the file. Checksums make updates slightly slower and the file slightly larger.

Setting `C` to `1` for a file that already has components gives a checksum to each component that has none. For a large file, this can take a long time.

## Compression

While `Z` is `1`, components are compressed with the LZ4 algorithm as they are written. LZ4 is fast, and compresses moderately. Only components are compressed, not the access matrix or other information in the file.

Changing `Z` does not change the components that are already in the file. This means that a file can have both compressed and uncompressed components, and reading a component decompresses it if necessary. The `Z` property can be set while the file is tied with [`⎕FSTIE`](fstie.md).

Compression makes reading and writing large components faster when access to the file is slow compared with the processor, for example across a network. When access to the file is fast compared with the processor, compression can make reading and writing slower. Whether components larger than 2 GB are compressed also depends on [`3012⌶`](../primitive-operators/i-beam/enable-compression-of-large-components.md).

## Unicode

If `U` is `1`, characters are written as Unicode arrays. If `U` is `0`, characters are written as arrays whose [`⎕DR`](dr.md) type is 82, which the Classic edition can read, and writing a character that is not in [`⎕AVU`](avu.md) signals `TRANSLATION ERROR`.

<h3 class="example">Example</h3>

```apl
      'U' 0 ⎕FPROPS 1
1
      'Gdańsk' ⎕FAPPEND 1
TRANSLATION ERROR: Unicode character ⎕UCS 324 (U+0144) not in ⎕AVU
      'Gdańsk'⎕FAPPEND 1
              ∧
```

!!! Info "Information"
    Component files that have both journaling and checksum properties set to `0` have been deprecated, and component files with this combination of properties are read-only, except that `⎕FPROPS` can set their `J` and `C` properties. Dyalog Ltd recommends using `⎕FPROPS` to convert any such files to have different properties. [Deprecated Functionality](../../release-notes/announcements/deprecated-functionality.md#identifying-deprecated-files) in the Release Notes explains how to identify such files.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FPROPS FPROPS
</div>
