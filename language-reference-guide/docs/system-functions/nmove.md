---
search:
  boost: 2
---

# <span>Move Native Files/Directories</span> `{R}←X ⎕NMOVE Y`{{key}}

This function moves files and directories. [`⎕NCOPY`](ncopy.md) copies them instead.

Where it can, `⎕NMOVE` renames each item, which is fast when the source and destination are on the same file system. Otherwise, it [copies the item and deletes the original](#copying-and-deleting), unless the [`RenameOnly`](#variant-option-renameonly) variant option is `1`.

<h2 class="example">Example</h2>

```apl
      'January' ⎕NPUT 'sales.txt'
      'sales.old' ⎕NMOVE 'sales.txt'
      ⎕NEXISTS 'sales.txt' 'sales.old'
0 1
```

## Right Argument

`Y` is the name of a file or directory to move, as a character scalar or vector, or a vector of character vectors containing zero or more names. Each name is a relative or absolute path that follows the conventions of the operating system.

Each name must exist; otherwise, `⎕NMOVE` signals `FILE ACCESS ERROR`. Moving a directory moves all its contents. If a name is a symbolic link, `⎕NMOVE` moves the link, not its target. The directories `.` and `..` cannot be moved, and a directory cannot be moved into itself.

The names are moved in order. If an error occurs, `⎕NMOVE` stops and signals it. The items before the one that failed are moved, and there is no result to report how many.

## Left Argument

`X` is the name of the destination, as a character scalar or vector:

- If `X` is an existing directory, each item in `Y` is moved into it, keeping its name.
- Otherwise, `X` is the new name of the item, and its path must exist.

`X` must be an existing directory if `Y` has more than one name, or if the [`Wildcard`](#variant-option-wildcard) variant option is `1`.

If a file of the new name already exists, the [`IfExists`](#variant-option-ifexists) variant option determines what happens. Whatever its value, `⎕NMOVE` signals `FILE NAME ERROR` instead of putting a directory in place of an existing file, or a file in place of an existing directory.

<h3 class="example">Example</h3>

Continuing the example at the start of this page:

```apl
      ⎕MKDIR 'archive'
      'archive' ⎕NMOVE 'sales.old'
      ⎕NEXISTS 'archive/sales.old'
1
```

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) count of the items moved for each name in `Y`: `1` if the item was moved, and `0` if the [`IfExists`](#variant-option-ifexists) variant option skipped it. A directory counts as `1`, whatever it contains. If `Y` is a vector of names, `R` is a vector of the same length; otherwise, `R` is a scalar.

<h3 class="example">Example</h3>

```apl
      'February' ⎕NPUT 'costs.txt'
      'March' ⎕NPUT 'staff.txt'
      ⎕←'archive' ⎕NMOVE 'costs.txt' 'staff.txt'
1 1
```

## Copying and Deleting

When `⎕NMOVE` cannot rename an item, and the [`RenameOnly`](#variant-option-renameonly) variant option is `0`, it copies the item and then deletes the original. A move of this kind:

- takes longer than a rename
- keeps the modification times of the files, but can change other attributes, such as their owner
- needs read permission for every file in a directory that is moved
- leaves files and directories in both places if it fails part of the way through, but never deletes an original before it has been copied

## Variant Options

`⎕NMOVE` supports four variant options, `Wildcard`, `IfExists`, `RenameOnly`, and `ProgressCallback`, specified using the _variant_ operator [`⍠`](../primitive-operators/variant.md), summarised in [](#variantoptionsfornmove), and described in detail beneath it. The principal option is `Wildcard`.

Table: Variant options for `⎕NMOVE` { #variantoptionsfornmove }

|Variant Option|Value|Effect|
|---|:---:|---|
|[`Wildcard`](#variant-option-wildcard)<br><small>principal</small>|`0`<br><small>(default)</small>|Each name in `Y` is a literal name|
|_-  -_|`1`|Each name in `Y` is a pattern|
|[`IfExists`](#variant-option-ifexists)|`'Error'`<br><small>(default)</small>|An existing file signals an error|
|_-  -_|`'Skip'`|An existing file is kept|
|[`RenameOnly`](#variant-option-renameonly)|`0`<br><small>(default)</small>|An item that cannot be renamed is copied, and the original deleted|
|_-  -_|`1`|An item that cannot be renamed signals an error|
|[`ProgressCallback`](#variant-option-progresscallback)|The name of a callback function|A function is called as the move progresses|

### Variant Option: `Wildcard`

The `Wildcard` variant option (a Boolean) specifies whether the names in `Y` are patterns. The default is `0`.

|`Wildcard`|Effect|
|---|---|
|`0`<br><small>(default)</small>|Each name in `Y` is a literal name|
|`1`|Each name in `Y` is a pattern that can match zero or more files and directories|

In a pattern, `*` matches zero or more characters and `?` matches exactly one character. Only the base name and extension, the last two parts that [`⎕NPARTS`](nparts.md) reports, can contain these characters; the path is literal. Names are matched case sensitively, except on Microsoft Windows and macOS. The names `.` and `..` never match, but other names that begin with `.` match like any others.

When `Wildcard` is `1`, `⎕NMOVE` moves every match into `X`, and the corresponding item of `R` is the number of matches moved. A pattern that matches nothing gives `0`.

<h4 class="example">Example</h4>

```apl
      'Log 1' ⎕NPUT 'app1.log'
      'Log 2' ⎕NPUT 'app2.log'
      ⎕←'archive'(⎕NMOVE⍠1)'*.log'
2
```

### Variant Option: `IfExists`

The `IfExists` variant option specifies what happens when a file is to be moved to a name that already exists:

- `'Error'` – `⎕NMOVE` signals `FILE NAME ERROR`
- `'Skip'` – the existing file is kept, and the source is not moved

The default is `'Error'`.

<h4 class="example">Example</h4>

```apl
      'January, revised' ⎕NPUT 'sales.old'
      ⎕←'archive'(⎕NMOVE⍠'IfExists' 'Skip')'sales.old'
0
      ⎕NEXISTS 'sales.old'
1
```

### Variant Option: `RenameOnly`

The `RenameOnly` variant option (a Boolean) specifies whether `⎕NMOVE` only renames items. The default is `0`, meaning that an item that cannot be renamed is [copied and then deleted](#copying-and-deleting). If `RenameOnly` is `1`, an item that cannot be renamed, for example because the destination is on another file system, signals `FILE ACCESS ERROR`, and the item stays where it is.

### Variant Option: `ProgressCallback`

The `ProgressCallback` variant option specifies a function that `⎕NMOVE` calls as the operation progresses, with any data to pass to it. [Progress Callbacks](../../programming-reference-guide/native-files.md#progress-callbacks) describes the function and its arguments. The first item of the right argument of the function is `'⎕NMOVE'`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NMOVE NMOVE
</div>
