---
search:
  boost: 2
---

# <span>Flush Files to Disk</span> `{R}←⎕FUNTIE ⍬`{{key}}

This function flushes the interpreter's internal file buffers and asks the operating system to write the updates to all tied files to disk, both component files and native files. No files are untied. [`⎕NUNTIE ⍬`](nuntie.md) does the same. `⎕FUNTIE ⍬` is not subject to access control.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      'January' ⎕FAPPEND 1
      ⎕FUNTIE ⍬
      ⎕FNUMS
1
```

Flushing protects the data of an application against a system failure, at the expense of performance. [The Effect of Buffering](../../programming-reference-guide/component-files/the-effect-of-buffering.md) explains why. [Untying](funtie-untie.md) a file does not flush it.

## Right Argument

The argument is an empty vector.

## Result

`R` is an empty numeric vector, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FUNTIE FUNTIE
</div>
