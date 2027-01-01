---
search:
  boost: 2
---

# <span>Untie Component Files</span> `{R}←⎕FUNTIE Y`{{key}}

This function unties component files, which makes their tie numbers available for other files. `⎕FUNTIE` is not subject to access control.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'costs' ⎕FCREATE 2
      ⎕FUNTIE 1
      ⎕FNUMS
2
```

## Right Argument

`Y` is a simple integer scalar or non-empty vector of [tie numbers](../../programming-reference-guide/component-files/component-files.md#tie-numbers). An element that is not the tie number of a tied file has no effect. If `Y` is empty, `⎕FUNTIE` [flushes files to disk](funtie-flush.md) instead.

Untying a file does not make the operating system write its updates to disk.

!!! Hint "Hints and Recommendations"
    `⎕FUNTIE ⎕FNUMS,0` unties all the component files that are tied. The `0` has no effect, but keeps the argument from being empty when no component files are tied, as an empty [`⎕FNUMS`](fnums.md) on its own would flush files to disk instead.

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) vector of the tie numbers of the files that were untied.

<h3 class="example">Example</h3>

```apl
      ⎕←⎕FUNTIE 2 7
2
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FUNTIE FUNTIE
</div>
