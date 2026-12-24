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

`Y` is a simple integer scalar or vector of [tie numbers](../../programming-reference-guide/component-files/component-files.md#tie-numbers). An element that is not the tie number of a tied file has no effect.

`⎕FUNTIE ⎕FNUMS` unties all the component files that are tied.

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) vector of the tie numbers of the files that were untied.

<h3 class="example">Example</h3>

```apl
      ⎕←⎕FUNTIE 2 7
2
```

## Flushing Files to Disk

If `Y` is empty, no files are untied, but the interpreter's internal file buffers are flushed and the operating system is asked to write all file updates to disk. This protects the data of an application against a system failure, at the expense of performance. [The Effect of Buffering](../../programming-reference-guide/component-files/the-effect-of-buffering.md) explains why.

<h3 class="example">Example</h3>

```apl
      ⎕FUNTIE ⍬
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FUNTIE FUNTIE
</div>
