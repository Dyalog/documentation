---
search:
  boost: 2
---

# <span>Native File Tie Numbers</span> `R←⎕NNUMS`{{key}}

This function reports the tie numbers of the tied native files.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯16
      'costs.txt' ⎕NCREATE ¯2
      'expenses.txt' ⎕NCREATE ¯5
      ⎕NNUMS
¯16 ¯2 ¯5
```

## Result

`R` is an integer vector of the [tie numbers](ntie.md#right-argument) of the tied files, in the same order as the rows of the result of [`⎕NNAMES`](nnames.md). If no files are tied, `R` is empty.

The files are in the order in which they were tied, except that untying a file leaves its position vacant, and a file that is tied takes the first vacant position.

<h3 class="example">Example</h3>

```apl
      ⎕NUNTIE ¯16
      'budget.txt' ⎕NCREATE ¯7
      ⎕NNUMS
¯7 ¯2 ¯5
      ⎕NUNTIE ⎕NNUMS
      ⍴⎕NNUMS
0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NNUMS NNUMS
</div>
