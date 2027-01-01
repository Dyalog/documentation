---
search:
  boost: 2
---

# <span>Replace Component</span> `{R}←X ⎕FREPLACE Y`{{key}}

This function replaces the array in a component of a component file. `⎕FREPLACE` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 16.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'Jan' 'Feb' 'Mar' ⎕FAPPEND¨1
      'February' ⎕FREPLACE 1 2
      ⎕FREAD 1 2
February
```

## Left Argument

`X` is the new array for the component, as for the left argument of [`⎕FAPPEND`](fappend.md#left-argument), and need not have the size or type of the array that it replaces.

## Right Argument

`Y` is a simple integer vector:

|Element|Content|
|-------|-------|
|`Y[1]`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`Y[2]`|The component number|
|`Y[3]` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If the file has no component with the number `Y[2]`, `FILE INDEX ERROR` is signalled.

If the file is tied for reading only, `FILE ACCESS ERROR` is signalled, as the [`Mode`](ftie.md#variant-option-mode) variant option of [`⎕FTIE`](ftie.md) describes. If the new array would make the file larger than its [maximum size](fresize.md), `FILE FULL` is signalled.

## Result

`R` is the component number, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

## Component Information

`⎕FREPLACE` updates the [component information](frdci.md), which then gives the size of the new array, and the user number and time of the replacement.

!!! Info "Information"
    Component files that have both journaling and checksum properties set to `0` have been deprecated, and component files with this combination of properties are read-only. Dyalog Ltd recommends using [`⎕FPROPS`](fprops.md) to convert any such files to have different properties. [Deprecated Functionality](../../release-notes/announcements/deprecated-functionality.md#identifying-deprecated-files) in the Release Notes explains how to identify such files.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FREPLACE FREPLACE
</div>
