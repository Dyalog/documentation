---
search:
  boost: 2
---

# <span>Read File Access Matrix</span> `R←⎕FRDAC Y`{{key}}

This function reports the access matrix of a component file. `⎕FRDAC` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 4096.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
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

## Result

`R` is the access matrix, a simple integer matrix with three columns, as the [left argument](fstac.md#left-argument) of [`⎕FSTAC`](fstac.md) describes. A file whose access matrix has not been set has one with no rows.

<h3 class="example">Example</h3>

```apl
      'budget' ⎕FCREATE 2
      ⍴⎕FRDAC 2
0 3
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FRDAC FRDAC
</div>
