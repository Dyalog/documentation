---
search:
  boost: 2
---

# <span>Component File Size</span> `R←⎕FSIZE Y`{{key}}

This function reports the range of component numbers in a component file, and the size and maximum size of the file. `⎕FSIZE` requires any non-zero [access code](../../programming-reference-guide/component-files/component-files.md#permission-code).

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'Jan' 'Feb' 'Mar' ⎕FAPPEND¨1
      ⎕FSIZE 1
1 4 1376 1.844674407E19
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

## Result

`R` is a four-element numeric vector:

|Element|Content|
|-------|-------|
|`R[1]`|The number of the first component|
|`R[2]`|The number of the next component that [`⎕FAPPEND`](fappend.md) writes, which is one more than the number of the last component|
|`R[3]`|The size of the file in bytes|
|`R[4]`|The [maximum size](fresize.md) of the file in bytes|

If the file has no components, `R[1]` and `R[2]` are equal. If no maximum size has been set, `R[4]` is the largest size that a component file can have.

<h3 class="example">Example</h3>

The number of components in the file is the difference of the first two elements:

```apl
      -⍨/2↑⎕FSIZE 1
3
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FSIZE FSIZE
</div>
