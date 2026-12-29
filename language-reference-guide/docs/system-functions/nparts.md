---
search:
  boost: 2
---

# <span>File Name Parts</span> `R←{X}⎕NPARTS Y`{{key}}

This function splits file and directory names into their path, base name, and extension.

<h2 class="example">Example</h2>

```apl
      ⎕NPARTS 'reports/2026/sales.csv'
┌─────────────┬─────┬────┐
│reports/2026/│sales│.csv│
└─────────────┴─────┴────┘
```

## Right Argument

`Y` is a file or directory name, as a character scalar or vector, or a vector of character vectors containing zero or more names. The files and directories do not need to exist, and `⎕NPARTS` does not look for them.

## Left Argument

`X` is optional, and specifies whether (`1`) or not (`0`, default) to normalise each name before splitting it. Normalising a name:

- makes it an absolute path, relative to the current working directory
- removes `.` directories and repeated directory separators

On Microsoft Windows, normalising also changes each `\` to `/`, and resolves `..` directories. On other platforms, it leaves `..` directories in place, because a symbolic link can make `a/b/..` refer to a directory other than `a`.

<h3 class="example">Example</h3>

If the current working directory is `/home/user`:

```apl
      1 ⎕NPARTS './reports//sales.csv'
┌───────────────────┬─────┬────┐
│/home/user/reports/│sales│.csv│
└───────────────────┴─────┴────┘
```

`⊃1 ⎕NPARTS ''` is the current working directory, with `/` separators and a separator at the end. [`⎕SYSTEM.Directories.Current`](system.md#directoriescurrent) is a clearer way to get it, in the form that the operating system uses. For example, on Microsoft Windows:

```apl
      ⊃1 ⎕NPARTS ''
C:/t/
      ⎕SYSTEM.Directories.Current
C:\t
```

## Result

If `Y` is a single name, `R` is a 3-item vector of character vectors. If `Y` is a vector of names, `R` is a vector of such 3-item vectors, of the same length as `Y`.

|Item|Part|Description|
|---|---|---|
|`1⊃R`|Path|Everything up to and including the last directory separator, or empty if there is none|
|`2⊃R`|Base name|The rest of the name, without the extension|
|`3⊃R`|Extension|The part of the base name from its last `.`, or empty if there is none|

The directory separator is `/`, and on Microsoft Windows also `\`. A `.` at the start of the base name does not start an extension, and the names `.` and `..` have no extension. When `X` is `0`, the three parts together are the name itself.

<h3 class="example">Example</h3>

```apl
      ⎕NPARTS 'archive.tar.gz' '.profile' 'reports/'
┌──────────────────┬────────────┬────────────┐
│┌┬───────────┬───┐│┌┬────────┬┐│┌────────┬┬┐│
│││archive.tar│.gz││││.profile││││reports/││││
│└┴───────────┴───┘│└┴────────┴┘│└────────┴┴┘│
└──────────────────┴────────────┴────────────┘
```

!!! Hint "Hints and Recommendations"
    To change parts of a name, replace them in the result with the [_at_ (`@`)](../primitive-operators/at.md) operator, and catenate the parts:

    ```apl
          ∊(⊂'.bak')@3 ⎕NPARTS 'reports/sales.csv'
    reports/sales.bak
          ∊('archive/' '.bak')@1 3 ⎕NPARTS 'reports/sales.csv'
    archive/sales.bak
    ```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NPARTS NPARTS
</div>
