---
search:
  boost: 2
---

# <span>Append Component to File</span> `{R}←X ⎕FAPPEND Y`{{key}}

This function writes an array to a component file as a new component, after the last one. `⎕FAPPEND` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 8.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'January' ⎕FAPPEND 1
      ⎕FREAD 1 1
January
```

## Left Argument

`X` is the array to write. A namespace in `X` is written as a copy of its contents, and reading the component gives a new namespace. A class, or an instance of a class, in `X` signals `DOMAIN ERROR`.

<h3 class="example">Example</h3>

```apl
      totals←⎕NS ''
      totals.year←2026
      totals ⎕FAPPEND 1
      copy←⎕FREAD 1 2
      copy.year
2026
      copy≡totals
0
```

A function or operator cannot be written directly. Write its object representation, which [`⎕OR`](or.md) gives, and use [`⎕FX`](fx.md) to re-create the function or operator from the component.

<h3 class="example">Example</h3>

```apl
      double←{2×⍵}
      (⎕OR 'double') ⎕FAPPEND 1
      ⎕EX 'double'
      ⎕FX ⎕FREAD 1 3
      double 21
42
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If the file is tied for reading only, `FILE ACCESS ERROR` is signalled, as the [`Mode`](ftie.md#variant-option-mode) variant option of [`⎕FTIE`](ftie.md) describes. If the new component would make the file larger than its [maximum size](fresize.md), `FILE FULL` is signalled.

## Result

`R` is the [shy](../../programming-reference-guide/introduction/results.md#shy-results) component number of the new component, which is the second element of the result of [`⎕FSIZE`](fsize.md) before the append.

<h3 class="example">Example</h3>

```apl
      ⎕←'February' 'March' ⎕FAPPEND¨1
4 5
```

!!! Info "Information"
    Component files that have both journaling and checksum properties set to `0` have been deprecated, and component files with this combination of properties are read-only. Dyalog Ltd recommends using [`⎕FPROPS`](fprops.md) to convert any such files to have different properties. [Deprecated Functionality](../../release-notes/announcements/deprecated-functionality.md#identifying-deprecated-files) in the Release Notes explains how to identify such files.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FAPPEND FAPPEND
</div>
