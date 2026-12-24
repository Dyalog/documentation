---
search:
  boost: 2
---

# <span>Copy Component File</span> `R←X ⎕FCOPY Y`{{key}}

This function copies a tied component file to a new file, and [ties the new file for exclusive use](ftie.md). `⎕FCOPY` requires at least one of the [access codes](../../programming-reference-guide/component-files/component-files.md#permission-code) of [`⎕FREAD`](fread.md) (1), [`⎕FRDCI`](frdci.md) (512), and [`⎕FRDAC`](frdac.md) (4096).

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'January' ⎕FAPPEND 1
      'backup' ⎕FCOPY 1
2
      ⎕FREAD 2 1
January
```

## Left Argument

`X` is the name of the new file, as a character scalar or vector. The name follows the conventions of the operating system, and can be a relative or absolute path. If the name has no extension, the first extension in the [CFEXT](../../windows-installation-and-configuration-guide/configuration-parameters/cfext.md) configuration parameter is added, which is `.dcf` unless CFEXT is set. If a file with the name already exists, `FILE NAME ERROR` is signalled.

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file to copy|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

The file can be tied exclusively or [shared](fstie.md). In either case, `⎕FCOPY` does not let other tasks use the file while it runs, which can take a considerable time for a large file.

## Result

`R` is the tie number of the new file, which is the available tie number closest to zero. The new file is tied exclusively, even if the original file is [share-tied](fstie.md).

## The Copy

The new file has the same components and [access matrix](../../programming-reference-guide/component-files/component-files.md#file-access-control) as the original, and each component keeps the user number and the time at which it was written. The operating system gives the new file the time of the copy as its creation, modification, and access times.

`⎕FCOPY` reads each component and writes it to the new file again, in the form that the interpreter running `⎕FCOPY` and the properties of the new file give it, for example compressed, or with characters as Unicode arrays. As a result, the size of a component can differ from its size in the original file.

The new file has the same [properties](fprops.md) as the original, except that it is always a large-span (64-bit) file, and a journaling level or checksum option of `0` becomes `1`. The [variant options](#variant-options) can set all the properties except the span.

The copy is atomic. If an error occurs, such as a full disk, or a strong interrupt is issued, the copy is abandoned and the new file is not created.

<h3 class="example">Example</h3>

[`⎕FRDCI`](frdci.md) reports the size, the user number, and the time of writing of a component:

```apl
      (1↓⎕FRDCI 1 1)≡1↓⎕FRDCI 2 1
1
```

## Variant Options

`⎕FCOPY` supports five variant options, `J`, `C`, `Z`, `U`, and `S`, specified using the _variant_ operator [`⍠`](../primitive-operators/variant.md), summarised in [](#variantoptionsforfcopy), and described in detail beneath it. Each option sets one of the [properties](fprops.md) of the new file. The principal option sets `J` and `C` together.

Table: Variant options for `⎕FCOPY` { #variantoptionsforfcopy }

|Variant Option|Value|Effect|
|---|:---:|---|
|[Principal option](#principal-option)|`1`, `2`, or `3`|`J` is the value, and `C` is `1`|
|[`J`](#variant-option-j)|`0`|No journaling|
|_-  -_|`1`|Journaling level `1`|
|_-  -_|`2`|Journaling level `2`|
|_-  -_|`3`|Journaling level `3`|
|[`C`](#variant-option-c)|`0`|No checksums|
|_-  -_|`1`<br><small>(default)</small>|Checksums|
|[`Z`](#variant-option-z)|`0`|No compression|
|_-  -_|`1`|Compression|
|[`U`](#variant-option-u)|`0`|Characters are written as arrays of type 82|
|_-  -_|`1`|Characters are written as Unicode arrays|
|[`S`](#variant-option-s)|`64`<br><small>(default)</small>|Large span|

The defaults of `J`, `Z`, and `U` are taken from the original file, as their sections describe.

!!! Hint "Hints and Recommendations"
    Setting `('U' 0)` (no Unicode support) is discouraged, as it might cause the copy to fail with `TRANSLATION ERROR`. Similarly, using a Classic interpreter to copy files might result in `TRANSLATION ERROR`.

### Principal Option

The principal option is `1`, `2`, or `3`, and sets `J` and `C` together:

- `1` – sets `('J' 1)('C' 1)`.
- `2` – sets `('J' 2)('C' 1)`.
- `3` – sets `('J' 3)('C' 1)`.

<h4 class="example">Example</h4>

```apl
      'journal' (⎕FCOPY⍠3) 1
3
      'JC' ⎕FPROPS 3
3 1
```

### Variant Option: `J`

The `J` variant option sets the journaling level of the new file, which protects it against damage when the APL process or the operating system ends abnormally. The level is an integer from `0` to `3`. Every level except `1` requires the [`C`](#variant-option-c) property of the new file to be `1`, or `DOMAIN ERROR` is signalled. The default is the journaling level of the original file, or `1` if that is `0`.

### Variant Option: `C`

The `C` variant option (a Boolean) specifies whether the components of the new file have checksums, which [`⎕FCHK`](fchk.md) uses to repair a damaged file. The option can be `0` only if the journaling level of the new file is `1`. The default is `1`, whatever the checksum option of the original file.

### Variant Option: `Z`

The `Z` variant option (a Boolean) specifies whether components are compressed in the new file. The default is the compression of the original file.

<h4 class="example">Example</h4>

The third element of the result of [`⎕FSIZE`](fsize.md) is the size of the file in bytes. A compressed copy takes less space than an uncompressed copy of the same file:

```apl
      (1000⍴'January') ⎕FAPPEND 1
      'plain' ⎕FCOPY 1
4
      'archive' (⎕FCOPY⍠'Z' 1) 1
5
      ⎕FSIZE 4
1 3 2232 1.844674407E19
      ⎕FSIZE 5
1 3 1456 1.844674407E19
```

### Variant Option: `U`

The `U` variant option (a Boolean) specifies whether characters are written to the new file as Unicode arrays. If it is `0`, they are written as arrays whose [`⎕DR`](dr.md) type is 82. The default is the Unicode support of the original file.

### Variant Option: `S`

The `S` variant option sets the span of the new file. The only valid value is `64`, which is the default, whatever the span of the original file.

!!! Info "Information"
    Small-span (32-bit) component files are read-only. Dyalog Ltd recommends using `⎕FCOPY` to convert any such files to large-span (64-bit), as support for them is scheduled for removal in a future release. [Deprecated Functionality](../../release-notes/announcements/deprecated-functionality.md#deprecated-functionality-scheduled-for-removal) in the Release Notes explains how to identify code that uses small-span component files.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FCOPY FCOPY
</div>
