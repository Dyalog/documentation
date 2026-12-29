---
search:
  boost: 2
---

# <span>Share-Tie Component File</span> `{R}←X ⎕FSTIE Y`{{key}}

This function ties a component file for shared use, which lets other tasks share-tie it at the same time. `⎕FSTIE` requires any non-zero [access code](../../programming-reference-guide/component-files/component-files.md#permission-code).

Tasks that update a shared file can use [`⎕FHOLD`](fhold.md) to stop their updates from interfering with each other.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'January' ⎕FAPPEND 1
      ⎕FUNTIE 1
      'sales' ⎕FSTIE 1
      ⎕FREAD 1 1
January
```

## Left Argument

`X` is the name of an existing file, as a character scalar or vector. The name follows the conventions of the operating system, and can be a relative or absolute path. If the name has no extension, the extensions in the [CFEXT](../../windows-installation-and-configuration-guide/configuration-parameters/cfext.md) configuration parameter are tried in turn until the file is found.

If this task has already tied the file, or another task has tied it exclusively, `FILE TIED` is signalled.

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers), from `1` to `2147483647`, or `0`|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If `⊃Y` is `0`, the system allocates the available tie number closest to zero. Otherwise, `⊃Y` must not be the tie number of a tied file, or `FILE TIE ERROR` is signalled.

The row of the file's access matrix that matches the user number and the passnumber controls the access that the tie gives, and every later operation on the tie must give the same passnumber.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results) unless `⊃Y` is `0`.

<h3 class="example">Example</h3>

```apl
      ⎕FUNTIE 1
      'sales' ⎕FSTIE 0
1
```

## Variant Options

`⎕FSTIE` supports one variant option, `Mode`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator, and this is also the principal option.

### Variant Option: `Mode`

The `Mode` variant option specifies whether the file is tied for reading only or must be tied for writing. Writing to a component file is not always permitted, for example because of the permissions of the operating system, the host file system, or the [properties](fprops.md) of the file. The values are:

- `'P'` – the file is tied for writing if that is permitted, and otherwise for reading only.
- `'R'` – the file is tied for reading only.
- `'W'` – the file is tied for writing. If that is not permitted, `FILE ACCESS ERROR` is signalled.

The default is `'P'`. An attempt to write to a file that is tied for reading only signals `FILE ACCESS ERROR`.

The `Mode` variant option is independent of the [access matrix](../../programming-reference-guide/component-files/component-files.md#file-access-control).

<h4 class="example">Example</h4>

```apl
      ⎕FUNTIE 1
      'sales' (⎕FSTIE⍠'Mode' 'R') 1
      'February' ⎕FAPPEND 1
FILE ACCESS ERROR: sales.dcf: File opened read-only
      'February'⎕FAPPEND 1
                ∧
```

!!! Info "Information"
    Small-span (32-bit) component files are read-only, and support for them is scheduled for removal in a future release, after which it will not be possible to tie them. Dyalog Ltd recommends using [`⎕FCOPY`](fcopy.md) to convert such files to large-span (64-bit). [Deprecated Functionality](../../release-notes/announcements/deprecated-functionality.md#deprecated-functionality-scheduled-for-removal) in the Release Notes explains how to identify code that uses small-span component files.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FSTIE FSTIE
</div>
