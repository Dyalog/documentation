---
search:
  boost: 2
---

# <span>Delete Native File</span> `{R}←{X}⎕NDELETE Y`{{key}}

This function deletes files and directories.

<h2 class="example">Example</h2>

```apl
      'January' ⎕NPUT 'sales.txt'
      ⎕NDELETE 'sales.txt'
      ⎕NEXISTS 'sales.txt'
0
```

## Right Argument

`Y` is a file or directory name, as a character scalar or vector, or a vector of character vectors containing zero or more names. Each name is a relative or absolute path that follows the conventions of the operating system.

If a name is a symbolic link, `⎕NDELETE` deletes the link, not its target.

If a file or directory cannot be deleted, for example because it is in use or the user does not have permission, `⎕NDELETE` signals `FILE ACCESS ERROR`.

The names are deleted in order. If an error occurs, `⎕NDELETE` stops and signals it. The deletion is not atomic: the names before the one that failed are deleted, and there is no result to report how many.

## Left Argument

`X` is optional, and is a numeric scalar that specifies what to do with names that do not exist and directories that are not empty:

|`X`|Effect|
|---|---|
|`0`<br><small>(default)</small>|Each name must exist, and each directory must be empty|
|`1`|Names that do not exist are ignored|
|`2`|Directories are deleted with all their contents|
|`3`|Names that do not exist are ignored, and directories are deleted with all their contents|

If `X` is `0` or `2`, a name that does not exist signals `FILE NAME ERROR`. If `X` is `0` or `1`, a directory that is not empty signals `FILE ACCESS ERROR`.

<h3 class="example">Example</h3>

Continuing the example at the start of this page:

```apl
      ⎕NDELETE 'sales.txt'
FILE NAME ERROR: sales.txt: Invalid file or directory ("No such file or directory")
      ⎕NDELETE'sales.txt'
      ∧
      1 ⎕NDELETE 'sales.txt'
      ⎕MKDIR 'reports'
      'January' ⎕NPUT 'reports/sales.txt'
      ⎕NDELETE 'reports'
FILE ACCESS ERROR: reports: Unable to delete directory ("Directory not empty")
      ⎕NDELETE'reports'
      ∧
      2 ⎕NDELETE 'reports'
      ⎕NEXISTS 'reports'
0
```

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) count of the items deleted for each name in `Y`: `1` if the name was deleted, and `0` if it does not exist. A directory counts as `1`, whatever it contains. If `Y` is a vector of names, `R` is a vector of the same length; otherwise, `R` is a scalar.

<h3 class="example">Example</h3>

```apl
      'February' ⎕NPUT 'costs.txt'
      ⎕←1 ⎕NDELETE 'sales.txt' 'costs.txt'
0 1
```

## Variant Options

`⎕NDELETE` supports one variant option, `Wildcard`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator. The principal option is `Wildcard`.

### Variant Option: `Wildcard`

The `Wildcard` variant option (a Boolean) specifies whether the names in `Y` are patterns. The default is `0`.

|`Wildcard`|Effect|
|---|---|
|`0`<br><small>(default)</small>|Each name in `Y` is a literal name|
|`1`|Each name in `Y` is a pattern that can match zero or more files and directories|

In a pattern, `*` matches zero or more characters and `?` matches exactly one character. Only the base name and extension, the last two parts that [`⎕NPARTS`](nparts.md) reports, can contain these characters; the path is literal. Names are matched case sensitively, except on Microsoft Windows and macOS. The names `.` and `..` never match, but other names that begin with `.` match like any others.

When `Wildcard` is `1`, `⎕NDELETE` deletes every match, and the corresponding item of `R` is the number of matches. A pattern that matches nothing gives `0`, whatever `X` is.

<h4 class="example">Example</h4>

```apl
      'Log 1' ⎕NPUT 'app1.log'
      'Log 2' ⎕NPUT 'app2.log'
      ⎕←(⎕NDELETE⍠1)'*.log'
2
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NDELETE NDELETE
</div>
