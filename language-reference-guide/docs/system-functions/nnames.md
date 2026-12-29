---
search:
  boost: 2
---

# <span>Tied Native File Names</span> `R←⎕NNAMES`{{key}}

This function reports the names of the tied native files.

<h2 class="example">Example</h2>

```apl
      ⎕MKDIR 'reports'
      'sales.txt' ⎕NCREATE ¯16
      'reports/costs.txt' ⎕NCREATE ¯2
      'expenses.txt' ⎕NCREATE ¯5
      ⎕NNAMES
sales.txt        
reports/costs.txt
expenses.txt     
```

## Result

`R` is a character matrix with a row for each tied file. Each row is the name of the file as it was given when the file was tied or [renamed](nrename.md), padded with blanks to the length of the longest name.

The rows are in the same order as the tie numbers in the result of [`⎕NNUMS`](nnums.md). If no files are tied, `R` has 0 rows and 0 columns.

<h3 class="example">Example</h3>

```apl
      ⎕NNUMS,⎕NNAMES
¯16 sales.txt        
 ¯2 reports/costs.txt
 ¯5 expenses.txt     
      ⎕NUNTIE ⎕NNUMS
      ⍴⎕NNAMES
0 0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NNAMES NNAMES
</div>
