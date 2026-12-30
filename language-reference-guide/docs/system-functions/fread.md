---
search:
  boost: 2
---

# <span>Read Component</span> `R←⎕FREAD Y`{{key}}

This function reads the arrays in one or more components of a component file. [`⎕FAPPEND`](fappend.md) and [`⎕FREPLACE`](freplace.md) write arrays to it. `⎕FREAD` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 1.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'Jan' 'Feb' 'Mar' ⎕FAPPEND¨1
      ⎕FREAD 1 2
Feb
```

## Right Argument

`Y` is a two- or three-element vector of integers:

|Element|Content|
|-------|-------|
|`1⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y`|A component number, or a vector of component numbers|
|`3⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If the file has no component with one of the numbers in `2⊃Y`, `FILE INDEX ERROR` is signalled, and no components are read.

## Result

If `2⊃Y` is a scalar, `R` is the array in the component. If `2⊃Y` is a vector, `R` is a vector of the arrays in the components, in the order of `2⊃Y`.

<h3 class="example">Example</h3>

```apl
      ⎕FREAD 1 (3 1)
┌───┬───┐
│Mar│Jan│
└───┴───┘
```

## Reading Several Components

Reading a vector of components with one `⎕FREAD` is a single operation. When the file is [share-tied](fstie.md), another task cannot update the file between the reads of the individual components, without the need for [`⎕FHOLD`](fhold.md). A single `⎕FREAD` is also faster than reading the components one at a time, especially when the file is share-tied.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FREAD FREAD
</div>
