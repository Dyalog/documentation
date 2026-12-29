---
search:
  boost: 2
---

# <span>Copy Native Files/Directories</span> `{R}←X ⎕NCOPY Y`{{key}}

This function copies files and directories. [`⎕NMOVE`](nmove.md) moves them instead.

<h2 class="example">Example</h2>

```apl
      'January' ⎕NPUT 'sales.txt'
      'sales.bak' ⎕NCOPY 'sales.txt'
      ⊃⎕NGET 'sales.bak'
January
```

## Right Argument

`Y` is the name of a file or directory to copy, as a character scalar or vector, or a vector of character vectors containing zero or more names. Each name is a relative or absolute path that follows the conventions of the operating system.

Each name must [exist](nexists.md); otherwise, `⎕NCOPY` signals `FILE ACCESS ERROR`. Copying a directory copies all its contents. If a name is a symbolic link, `⎕NCOPY` copies its target, not the link. The directories `.` and `..` cannot be copied into an existing directory.

The names are copied in order. If an error occurs, `⎕NCOPY` stops and signals it. The copy is not atomic: the items before the one that failed are copied, part of a directory can be copied, and there is no result to report how much.

## Left Argument

`X` is the name of the destination, as a character scalar or vector:

- If `X` is an existing directory, each item in `Y` is copied into it, keeping its name.
- Otherwise, `X` is the new name of the item, and its path must exist.

`X` must be an existing directory if `Y` has more than one name, or if the [`Wildcard`](#variant-option-wildcard) variant option is `1`.

If a file of the new name already exists, the [`IfExists`](#variant-option-ifexists) variant option determines what happens. Whatever its value, `⎕NCOPY` signals `FILE NAME ERROR` instead of putting a directory in place of an existing file, or a file in place of an existing directory.

<h3 class="example">Example</h3>

Continuing the example at the start of this page:

```apl
      ⎕MKDIR 'backups'
      'backups' ⎕NCOPY 'sales.txt'
      ⎕NEXISTS 'backups/sales.txt'
1
```

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) count of the items copied for each name in `Y`: `1` if the item was copied, and `0` if the [`IfExists`](#variant-option-ifexists) variant option skipped it. A directory counts as `1`, whatever it contains. If `Y` is a vector of names, `R` is a vector of the same length; otherwise, `R` is a scalar.

<h3 class="example">Example</h3>

```apl
      'February' ⎕NPUT 'costs.txt'
      ⎕←'backups' ⎕NCOPY 'costs.txt' 'sales.bak'
1 1
      ⎕←'archive' ⎕NCOPY 'backups'
1
      ⎕NEXISTS 'archive/sales.txt' 'archive/costs.txt' 'archive/sales.bak'
1 1 1
```

## Variant Options

`⎕NCOPY` supports four variant options, `Wildcard`, `IfExists`, `PreserveAttributes`, and `ProgressCallback`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator, summarised in [](#variantoptionsforncopy), and described in detail beneath it. The principal option is `Wildcard`.

Table: Variant options for `⎕NCOPY` { #variantoptionsforncopy }

|Variant Option|Value|Effect|
|---|:---:|---|
|[`Wildcard`](#variant-option-wildcard)<br><small>principal</small>|`0`<br><small>(default)</small>|Each name in `Y` is a literal name|
|_-  -_|`1`|Each name in `Y` is a pattern|
|[`IfExists`](#variant-option-ifexists)|`'Error'`<br><small>(default)</small>|An existing file signals an error|
||`'Skip'`|An existing file is kept|
||`'Replace'`|An existing file is replaced|
|_-  -_|`'ReplaceIfNewer'`|An existing file is replaced if the source is newer|
|[`PreserveAttributes`](#variant-option-preserveattributes)|`0`<br><small>(default)</small>|Copied files do not keep the attributes of the source|
|_-  -_|`1`|Copied files keep the attributes of the source|
|[`ProgressCallback`](#variant-option-progresscallback)|The name of a callback function|A function is called as the copy progresses|

### Variant Option: `Wildcard`

The `Wildcard` variant option (a Boolean) specifies whether the names in `Y` are patterns. The default is `0`.

|`Wildcard`|Effect|
|---|---|
|`0`<br><small>(default)</small>|Each name in `Y` is a literal name|
|`1`|Each name in `Y` is a pattern that can match zero or more files and directories|

In a pattern, `*` matches zero or more characters and `?` matches exactly one character. Only the base name and extension, the last two parts that [`⎕NPARTS`](nparts.md) reports, can contain these characters; the path is literal. Names are matched case sensitively, except on Microsoft Windows and macOS. The names `.` and `..` never match, but other names that begin with `.` match like any others.

When `Wildcard` is `1`, `⎕NCOPY` copies every match into `X`, and the corresponding item of `R` is the number of matches copied. A pattern that matches nothing gives `0`.

<h4 class="example">Example</h4>

```apl
      ⎕MKDIR 'text'
      ⎕←'text'(⎕NCOPY⍠1)'*.txt'
2
```

### Variant Option: `IfExists`

The `IfExists` variant option specifies what happens when a file is to be copied to a name that already exists:

- `'Error'` – `⎕NCOPY` signals `FILE NAME ERROR`
- `'Skip'` – the existing file is kept, and the source is not copied
- `'Replace'` – the copy replaces the existing file
- `'ReplaceIfNewer'` – the copy replaces the existing file if the source was modified more recently, and otherwise the source is not copied

The default is `'Error'`. `IfExists` applies to files, including those in a directory that is copied into an existing directory of the same name: the two directories are merged, and `IfExists` decides each file that exists in both.

<h4 class="example">Example</h4>

```apl
      'January, revised' ⎕NPUT 'sales.txt' 1
      'backups' ⎕NCOPY 'sales.txt'
FILE NAME ERROR: backups/sales.txt: Already exists
      'backups'⎕NCOPY'sales.txt'
               ∧
      'backups'(⎕NCOPY⍠'IfExists' 'Replace')'sales.txt'
      ⊃⎕NGET 'backups/sales.txt'
January, revised
```

### Variant Option: `PreserveAttributes`

The `PreserveAttributes` variant option (a Boolean) specifies whether copied files keep the attributes of the source, such as the modification time and permissions, as far as the operating system and the file system allow. It does not apply to directories. The default is `0`.

When files are copied between file systems with different timestamp precision, the timestamps of the copies can differ slightly from those of the sources.

### Variant Option: `ProgressCallback`

The `ProgressCallback` variant option specifies a function that `⎕NCOPY` calls as the operation progresses, with any data to pass to it. [Progress Callbacks](../../programming-reference-guide/native-files.md#progress-callbacks) describes the function and its arguments. The first item of the right argument of the function is `'⎕NCOPY'`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NCOPY NCOPY
</div>
