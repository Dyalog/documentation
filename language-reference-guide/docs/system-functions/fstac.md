---
search:
  boost: 2
---

# <span>Set Component File Access Matrix</span> `{R}←X ⎕FSTAC Y`{{key}}

This function sets the access matrix of a component file, which controls which users can perform which operations on the file, and with which passnumbers. `⎕FSTAC` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 8192.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      0 ¯1 0 ⎕FSTAC 1
      ⎕FRDAC 1
0 ¯1 0
```

## Left Argument

`X` is a simple integer matrix with three columns and any number of rows, or a three-element vector for a matrix with one row. Each row allows a user, or all users, to perform a set of operations after tying the file with a passnumber:

|Column|Content|
|------|-------|
|`X[;1]`|The [user number](../../programming-reference-guide/component-files/component-files.md#user-number), or `0` for all users|
|`X[;2]`|The [permission code](../../programming-reference-guide/component-files/component-files.md#permission-code) of the operations, or `¯1` for all operations|
|`X[;3]`|The passnumber, or `0` for none|

Each element must be in the range `¯2147483648` to `2147483647`. A matrix with no rows removes all the rows, so that only the [owner](#how-the-access-matrix-applies) has access.

<h3 class="example">Example</h3>

With this access matrix, every user can tie the file with [`⎕FSTIE`](fstie.md) and read its components, and user 1001 can perform all operations after tying the file with passnumber 42:

```apl
      M←[   0  1  0
         1001 ¯1 42]
      M ⎕FSTAC 1
      ⎕FRDAC 1
   0  1  0
1001 ¯1 42
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If the file is tied for reading only, `FILE ACCESS ERROR` is signalled, as the [`Mode`](ftie.md#variant-option-mode) variant option of [`⎕FTIE`](ftie.md) describes.

## Result

`R` is the [shy](../../programming-reference-guide/introduction/results.md#shy-results) tie number of the file.

## How the Access Matrix Applies

When a user ties the file, the first row that has their user number or `0`, and the passnumber that they supply, decides which operations they can perform. If no row applies, the tie signals `FILE ACCESS ERROR`. Every later operation on the tie must supply the same passnumber, and must be one that the row allows, or it signals `FILE ACCESS ERROR`.

The owner of the file is the user whose user number created it, and rows for all users do not apply to the owner. Unless a row has the owner's user number, the owner has full access with passnumber `0`, and no access with any other passnumber. A new file has an access matrix with no rows. This means that only the owner has access to it.

A change to the access matrix takes effect at once, also for users who already have the file tied. [`⎕FHIST`](fhist.md#result) reports who last changed it, and when. A user with [user number `0`](../../programming-reference-guide/component-files/component-files.md#user-0) is not subject to the access matrix or to passnumbers.

<h3 class="example">Example</h3>

A row with the owner's user number restricts the owner too, and can remove the access code that the owner needs to change the access matrix again. Only a user with user number `0` can then change it:

```apl
      ⎕AI[1]
1000
      1000 1 0 ⎕FSTAC 1
      0 ¯1 0 ⎕FSTAC 1
FILE ACCESS ERROR: sales.dcf: Prohibited by access matrix
      0 ¯1 0 ⎕FSTAC 1
             ∧
```

!!! Info "Information"
    Component files that have both journaling and checksum properties set to `0` have been deprecated, and component files with this combination of properties are read-only. Dyalog Ltd recommends using [`⎕FPROPS`](fprops.md) to convert any such files to have different properties. [Deprecated Functionality](../../release-notes/announcements/deprecated-functionality.md#identifying-deprecated-files) in the Release Notes explains how to identify such files.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FSTAC FSTAC
</div>
