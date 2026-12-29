---
search:
  boost: 2
---

# <span>Untie Native Files</span> `{R}←⎕NUNTIE Y`{{key}}

This function unties native files, which makes their tie numbers available for other files.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'costs.txt' ⎕NCREATE ¯2
      ⎕NUNTIE ¯1
      ⎕NNUMS
¯2
```

## Right Argument

`Y` is a simple integer scalar or vector of [tie numbers](ntie.md#right-argument). An element that is not the tie number of a tied file has no effect.

`⎕NUNTIE ⎕NNUMS` unties all the native files that are tied.

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) vector of the tie numbers of the files that were untied.

<h3 class="example">Example</h3>

```apl
      ⎕←⎕NUNTIE ¯2 ¯7
¯2
```

## Flushing Files to Disk

If `Y` is empty, no files are untied, but all file buffers are flushed to disk.

<h3 class="example">Example</h3>

```apl
      ⎕NUNTIE ⍬
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NUNTIE NUNTIE
</div>
