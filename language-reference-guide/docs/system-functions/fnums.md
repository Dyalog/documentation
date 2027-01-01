---
search:
  boost: 2
---

# <span>Component File Tie Numbers</span> `R←⎕FNUMS`{{key}}

This function reports the tie numbers of the tied component files. `⎕FNUMS` is not subject to access control.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 16
      'costs' ⎕FCREATE 2
      'expenses' ⎕FCREATE 5
      ⎕FNUMS
16 2 5
```

## Result

`R` is an integer vector of the [tie numbers](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the tied files, in the same order as the rows of the result of [`⎕FNAMES`](fnames.md). If no files are tied, `R` is empty.

The files are in the order in which they were tied, except that untying a file leaves its position vacant, and a file that is tied takes the first vacant position.

<h3 class="example">Example</h3>

```apl
      ⎕FUNTIE 16
      'budget' ⎕FCREATE 7
      ⎕FNUMS
7 2 5
      ⎕FUNTIE ⎕FNUMS
      ⍴⎕FNUMS
0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FNUMS FNUMS
</div>
