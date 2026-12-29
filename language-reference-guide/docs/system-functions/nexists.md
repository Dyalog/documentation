---
search:
  boost: 2
---

# <span>Query Native File Existence</span> `R←⎕NEXISTS Y`{{key}}

This function reports whether files and directories exist.

<h2 class="example">Example</h2>

```apl
      ⎕NEXISTS 'sales.txt'
0
      'January' ⎕NPUT 'sales.txt'
      ⎕NEXISTS 'sales.txt'
1
```

## Right Argument

`Y` is a file or directory name, as a character scalar or vector, or a vector of character vectors containing zero or more names. Each name is a relative or absolute path that follows the conventions of the operating system. An empty name does not exist.

A symbolic link exists even if its target does not.

## Result

`R` is `1` for each name that exists, and `0` for each name that does not. If `Y` is a vector of names, `R` is a Boolean vector of the same length; otherwise, `R` is a Boolean scalar.

<h3 class="example">Example</h3>

Continuing the example at the start of this page:

```apl
      ⎕MKDIR 'reports'
      ⎕NEXISTS 'sales.txt' 'reports' 'costs.txt'
1 1 0
```

## Variant Options

`⎕NEXISTS` supports one variant option, `Wildcard`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator. The principal option is `Wildcard`.

### Variant Option: `Wildcard`

The `Wildcard` variant option (a Boolean) specifies whether the names in `Y` are patterns. The default is `0`.

|`Wildcard`|Effect|
|---|---|
|`0`<br><small>(default)</small>|Each name in `Y` is a literal name|
|`1`|Each name in `Y` is a pattern that can match zero or more files and directories|

In a pattern, `*` matches zero or more characters and `?` matches exactly one character. Only the base name and extension, the last two parts that [`⎕NPARTS`](nparts.md) reports, can contain these characters; the path is literal. Names are matched case sensitively, except on Microsoft Windows and macOS. The names `.` and `..` never match, but other names that begin with `.` match like any others.

When `Wildcard` is `1`, each item of `R` reports whether the pattern matches at least one file or directory.

<h4 class="example">Example</h4>

```apl
      (⎕NEXISTS⍠1)'*.txt' '*.csv'
1 0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NEXISTS NEXISTS
</div>
