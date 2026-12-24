---
search:
  boost: 2
---

# <span>Read Component Information</span> `R←⎕FRDCI Y`{{key}}

This function reports the size of a component of a component file, and who last wrote it and when. `⎕FRDCI` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 512.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'January' ⎕FAPPEND 1
      ⎕FRDCI 1 1
136 1000 1.078809071E11
```

## Right Argument

`Y` is a simple integer vector:

|Element|Content|
|-------|-------|
|`Y[1]`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`Y[2]`|The component number|
|`Y[3]` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If the file has no component with the number `Y[2]`, `FILE INDEX ERROR` is signalled.

## Result

`R` is a three-element numeric vector:

|Element|Content|
|-------|-------|
|`R[1]`|The size of the component in bytes, which is the space that it takes in the file|
|`R[2]`|The [user number](../../programming-reference-guide/component-files/component-files.md#user-number) of the user who last wrote the component|
|`R[3]`|The time at which the component was last written, in 60ths of a second since 1970-01-01 00:00 UTC|

[`⎕FAPPEND`](fappend.md) and [`⎕FREPLACE`](freplace.md) write components. [`⎕FCOPY`](fcopy.md) keeps the user number and time of each component, but the size can change.

<h3 class="example">Example</h3>

[`⎕DT`](dt.md) code `2` is the time format of `R[3]`:

```apl
      ⊃2 'YYYY-MM-DD hh:mm' ⎕DT 3⊃⎕FRDCI 1 1
2026-12-23 08:38
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FRDCI FRDCI
</div>
