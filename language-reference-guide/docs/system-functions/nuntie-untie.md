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

`Y` is a simple integer scalar or non-empty vector of [tie numbers](ntie.md#right-argument). An element that is not the tie number of a tied file has no effect. If `Y` is empty, `⎕NUNTIE` [flushes files to disk](nuntie-flush.md) instead.

Untying a file does not make the operating system write its updates to disk.

!!! Hint "Hints and Recommendations"
    `⎕NUNTIE ⎕NNUMS,0` unties all the native files that are tied. The `0` has no effect, but keeps the argument from being empty when no native files are tied, as an empty [`⎕NNUMS`](nnums.md) on its own would flush files to disk instead.

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) vector of the tie numbers of the files that were untied.

<h3 class="example">Example</h3>

```apl
      ⎕←⎕NUNTIE ¯2 ¯7
¯2
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NUNTIE NUNTIE
</div>
