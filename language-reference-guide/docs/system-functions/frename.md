---
search:
  boost: 2
---

# <span>Rename Component File</span> `{R}←X ⎕FRENAME Y`{{key}}

This function renames a component file, which stays tied. `⎕FRENAME` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 128.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'sales2026' ⎕FRENAME 1
      ⎕FNAMES
sales2026
```

## Left Argument

`X` is the new name of the file, as a character scalar or vector. The name follows the conventions of the operating system, and can be a relative or absolute path, including one in another directory. If the name has no extension, the first extension in the [CFEXT](../../windows-installation-and-configuration-guide/configuration-parameters/cfext.md) configuration parameter is added, which is `.dcf` unless CFEXT is set.

If a file with the new name already exists, `FILE NAME ERROR` is signalled.

<h3 class="example">Example</h3>

```apl
      ⎕MKDIR 'archive'
      'archive/sales2026' ⎕FRENAME 1
      ⎕FNAMES
archive/sales2026
      ⎕NEXISTS 'archive/sales2026.dcf'
1
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

The file must be tied [exclusively](ftie.md), or `FILE ACCESS ERROR` is signalled.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

!!! Hint "Hints and Recommendations"
    `⎕FUNTIE new ⎕FRENAME old ⎕FTIE 0` renames a component file that is not tied, because [`⎕FTIE`](ftie.md) with a tie number of `0` returns the tie number that it allocates. [`⎕NMOVE`](nmove.md) can move several files that are not tied to another directory at once, given their names with extensions.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FRENAME FRENAME
</div>
