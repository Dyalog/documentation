---
search:
  boost: 2
---

# <span>Create Component File</span> `{R}←X ⎕FCREATE Y`{{key}}

This function creates a component file and [ties it for exclusive use](ftie.md). The new file has no components.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      ⎕FNAMES
sales
      ⎕NEXISTS 'sales.dcf'
1
```

## Left Argument

`X` is the name of the new file, as a character scalar or vector, or a two-element vector of the name and the maximum size of the file in bytes.

The name follows the conventions of the operating system, and can be a relative or absolute path. If the name has no extension, the first extension in the [CFEXT](../../windows-installation-and-configuration-guide/configuration-parameters/cfext.md) configuration parameter is added, which is `.dcf` unless CFEXT is set. If a file with the name already exists, `FILE NAME ERROR` is signalled.

A maximum size of `0`, or no maximum size, means the largest size that a component file can have. The maximum size applies until [`⎕FRESIZE`](fresize.md) changes it, and an update that would make the file larger signals `FILE FULL`.

<h3 class="example">Example</h3>

The fourth element of the result of [`⎕FSIZE`](fsize.md) is the maximum size:

```apl
      'costs' 200000 ⎕FCREATE 2
      ⎕FSIZE 2
1 1 304 200000
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers), from `1` to `2147483647`, or `0`|
|`2⊃Y` (optional)|`64`, the span of the file|

If `⊃Y` is `0`, the system allocates the available tie number closest to zero. Otherwise, `⊃Y` must not be the tie number of a tied file, or `FILE TIE ERROR` is signalled.

!!! Legacy "Legacy"
    The second element of `Y` sets the span of the file, which in earlier versions of Dyalog could be `32` or `64`. Small-span (32-bit) component files can no longer be created; this element is retained for backwards compatibility purposes.

## Result

`R` is the tie number of the new file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results) unless `⊃Y` is `0`.

<h3 class="example">Example</h3>

```apl
      'expenses' ⎕FCREATE 0
3
```

## Access Matrix

The new file has an empty [access matrix](../../programming-reference-guide/component-files/component-files.md#file-access-control). This gives its owner full access with passnumber `0`, and gives other users no access. `⎕FCREATE` itself is not subject to access control.

<h3 class="example">Example</h3>

```apl
      ⍴⎕FRDAC 1
0 3
```

## Variant Options

`⎕FCREATE` supports five variant options, `J`, `C`, `Z`, `U`, and `S`, specified using the _variant_ operator [`⍠`](../primitive-operators/variant.md), summarised in [](#variantoptionsforfcreate), and described in detail beneath it. Each option sets one of the [properties](fprops.md) of the new file. The principal option sets `J` and `C` together.

Table: Variant options for `⎕FCREATE` { #variantoptionsforfcreate }

|Variant Option|Value|Effect|
|---|:---:|---|
|[Principal option](#principal-option)|`1`, `2`, or `3`|`J` is the value, and `C` is `1`|
|[`J`](#variant-option-j)|`0`|No journaling|
|_-  -_|`1`<br><small>(default)</small>|Journaling level `1`|
|_-  -_|`2`|Journaling level `2`|
|_-  -_|`3`|Journaling level `3`|
|[`C`](#variant-option-c)|`0`|No checksums|
|_-  -_|`1`<br><small>(default)</small>|Checksums|
|[`Z`](#variant-option-z)|`0`<br><small>(default)</small>|No compression|
|_-  -_|`1`|Compression|
|[`U`](#variant-option-u)|`0`|Characters are written as arrays of type 82|
|_-  -_|`1`<br><small>(default)</small>|Characters are written as Unicode arrays|
|[`S`](#variant-option-s)|`64`<br><small>(default)</small>|Large span|

!!! Info "Information"
    Component files that have both journaling and checksum properties set to `0` have been deprecated, and it is no longer possible to create files with this combination of properties. [Deprecated Functionality](../../release-notes/announcements/deprecated-functionality.md#deprecated-functionality-scheduled-for-removal) in the Release Notes explains how to identify code that creates such files in an existing codebase.

### Principal Option

The principal option is `1`, `2`, or `3`, and sets `J` and `C` together:

- `1` – sets `('J' 1)('C' 1)`.
- `2` – sets `('J' 2)('C' 1)`.
- `3` – sets `('J' 3)('C' 1)`.

<h4 class="example">Example</h4>

```apl
      'journal' (⎕FCREATE⍠3) 4
      'JC' ⎕FPROPS 4
3 1
```

### Variant Option: `J`

The `J` variant option sets the journaling level of the new file, which protects it against damage when the APL process or the operating system ends abnormally. The level is an integer from `0` to `3`. Every level except `1` requires the [`C`](#variant-option-c) property of the new file to be `1`, or `DOMAIN ERROR` is signalled. The default is `1`, unless the [APL_FCREATE_PROPS_J](../../windows-installation-and-configuration-guide/configuration-parameters/apl-fcreate-props-j.md) configuration parameter sets another level.

### Variant Option: `C`

The `C` variant option (a Boolean) specifies whether the components of the new file have checksums, which [`⎕FCHK`](fchk.md) uses to repair a damaged file. The option can be `0` only if the journaling level of the new file is `1`. The default is `1`, unless the [APL_FCREATE_PROPS_C](../../windows-installation-and-configuration-guide/configuration-parameters/apl-fcreate-props-c.md) configuration parameter sets `0`.

### Variant Option: `Z`

The `Z` variant option (a Boolean) specifies whether components are compressed when they are written to the new file. The default is `0`.

<h4 class="example">Example</h4>

The third element of the result of [`⎕FSIZE`](fsize.md) is the size of the file in bytes. The same data takes less space in a compressed file than in the uncompressed file `sales`:

```apl
      'archive' (⎕FCREATE⍠'Z' 1) 5
      data←1000⍴'January'
      data ⎕FAPPEND 1
      data ⎕FAPPEND 5
      ⎕FSIZE 1
1 2 2096 1.844674407E19
      ⎕FSIZE 5
1 2 1216 1.844674407E19
```

### Variant Option: `U`

The `U` variant option (a Boolean) specifies whether characters are written to the new file as Unicode arrays. If it is `0`, they are written as arrays whose [`⎕DR`](dr.md) type is 82. The default is `1` in the Unicode edition and `0` in the Classic edition.

### Variant Option: `S`

The `S` variant option sets the span of the new file. The only valid value is `64`, which is the default.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FCREATE FCREATE
</div>
