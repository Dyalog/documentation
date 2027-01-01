---
search:
  boost: 2
---

# <span>Flush Files to Disk</span> `{R}←⎕NUNTIE ⍬`{{key}}

This function asks the operating system to write the updates to all tied files to disk, both native files and component files. No files are untied. [`⎕FUNTIE ⍬`](funtie.md) does the same.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      ⎕NUNTIE ⍬
      ⎕NNUMS
¯1
```

The native file functions pass each update to the operating system at once, but the operating system can keep updates in memory and write them to disk later. Flushing protects the data of an application against a system failure, at the expense of performance. [Untying](nuntie-untie.md) a file does not flush it.

## Right Argument

The argument is an empty vector.

## Result

`R` is an empty numeric vector, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).
<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NUNTIE NUNTIE
</div>
