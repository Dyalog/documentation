---
search:
  boost: 2
---

# <span>Create Native File</span> `{R}←X ⎕NCREATE Y`{{key}}

This function creates a native file and ties it. [`⎕NTIE`](ntie.md) ties a file that already [exists](nexists.md).

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      ⎕NUNTIE ¯1
      ⊃⎕NGET 'sales.txt'
January
```

## Left Argument

`X` is the name of the new file, as a character scalar or vector. The name follows the conventions of the operating system, and can be a relative or absolute path. The directory that is to contain the file must exist.

If the file cannot be created, for example because a file with the name exists, `FILE NAME ERROR` is signalled. The [`IfExists`](#variant-option-ifexists) variant option can make `⎕NCREATE` replace an existing file instead.

The file is tied with [mode](ntie.md#mode) `66`, for reading and writing, and other ties can also read and write it.

!!! unix "Dyalog on Unix"
    The file is created with read and write permission for all users, as restricted by the umask of the process.

## Right Argument

`Y` is the tie number for the file, as a simple integer scalar from `¯1` to `¯2147483648`, or `0`. If `Y` is `0`, the system allocates the available tie number closest to zero. Otherwise, `Y` must not be the tie number of a tied file, or `FILE TIE ERROR` is signalled.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results) unless `Y` is `0`.

<h3 class="example">Example</h3>

```apl
      'costs.txt' ⎕NCREATE 0
¯1
```

## Variant Options

`⎕NCREATE` supports two variant options, `Unique` and `IfExists`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator, summarised in [](#variantoptionsforncreate), and described in detail beneath it. There is no principal option.

Table: Variant options for `⎕NCREATE` { #variantoptionsforncreate }

|Variant Option|Value|Effect|
|---|:---:|---|
|[`Unique`](#variant-option-unique)|`0`<br><small>(default)</small>|The file has the name `X`|
|_-  -_|`1`|The file has a unique name based on `X`|
|[`IfExists`](#variant-option-ifexists)|`'Error'`<br><small>(default)</small>|An existing file signals `FILE NAME ERROR`|
|_-  -_|`'Replace'`|An existing file is replaced by an empty file|

### Variant Option: `Unique`

The `Unique` variant option (a Boolean) specifies whether (`1`) or not (`0`, default) to give the file a unique name, formed by adding six random letters and digits to the base name of `X`, which is the second item of the result of [`⎕NPARTS`](nparts.md). [`⎕NNAMES`](nnames.md) reports the name that the file is given.

<h4 class="example">Example</h4>

```apl
      'sales.txt' (⎕NCREATE⍠'Unique' 1) 0
¯2
      ⎕NNAMES
costs.txt      
salescJQ8NH.txt
```

### Variant Option: `IfExists`

The `IfExists` variant option specifies what happens if a file with the name `X` exists:

|`IfExists`|Effect|
|---|---|
|`'Error'`<br><small>(default)</small>|`FILE NAME ERROR` is signalled|
|`'Replace'`|The file is replaced by an empty file|

A file that is tied with the name `X` is never replaced, and `FILE NAME ERROR` is signalled whatever the value of `IfExists`. `IfExists` has no effect if [`Unique`](#variant-option-unique) is `1`.

<h4 class="example">Example</h4>

```apl
      ⎕NUNTIE ⎕NNUMS
      'sales.txt' (⎕NCREATE⍠'IfExists' 'Replace') ¯1
      ⎕NSIZE ¯1
0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NCREATE NCREATE
</div>
