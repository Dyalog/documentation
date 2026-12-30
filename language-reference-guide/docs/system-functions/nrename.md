---
search:
  boost: 2
---

# <span>Rename Native File</span> `{R}←X ⎕NRENAME Y`{{key}}

This function renames a tied native file, which stays tied. [`⎕NMOVE`](nmove.md) renames files that are not tied.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'sales2026.txt' ⎕NRENAME ¯1
      ⎕NNAMES
sales2026.txt
```

## Left Argument

`X` is the new name of the file, as a character scalar or vector. The name follows the conventions of the operating system, and can be a relative or absolute path, including one in another directory. The directory must [exist](nexists.md).

If a file is tied with the new name, `DOMAIN ERROR` is signalled. If the file cannot be renamed, for example because a file or directory with the new name exists, `FILE NAME ERROR` is signalled and the file keeps its name.

!!! unix "Dyalog on Unix"
    The new name must be on the same file system as the file. A new name on another file system signals `FILE NAME ERROR`.

<h3 class="example">Example</h3>

```apl
      ⎕MKDIR 'archive'
      'archive/sales2026.txt' ⎕NRENAME ¯1
      ⎕NNAMES
archive/sales2026.txt
```

## Right Argument

`Y` is the [tie number](ntie.md#right-argument) of the file, as a simple integer scalar. If it is not the tie number of a tied file, `FILE TIE ERROR` is signalled.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<h3 class="example">Example</h3>

```apl
      ⎕←'sales.txt' ⎕NRENAME ¯1
¯1
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NRENAME NRENAME
</div>
