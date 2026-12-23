---
search:
  boost: 2
---

# <span>Tied Component File Names</span> `R←⎕FNAMES`{{key}}

This function reports the names of the tied component files. `⎕FNAMES` is not subject to access control.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 16
      'costs.dcf' ⎕FCREATE 2
      'expenses' ⎕FCREATE 5
      ⎕FNAMES
sales
costs.dcf
expenses
```

## Result

`R` is a character matrix with a row for each tied file. Each row is the name of the file as it was given when the file was tied or [renamed](frename.md), padded with blanks to the length of the longest name. Under Microsoft Windows, each `/` in a name is replaced by `\`.

The rows are in the same order as the tie numbers in the result of [`⎕FNUMS`](fnums.md). If no files are tied, `R` has 0 rows and 0 columns.

<h3 class="example">Example</h3>

```apl
      ⎕FNUMS,⎕FNAMES
16 sales
 2 costs.dcf
 5 expenses
      ⎕FUNTIE ⎕FNUMS
      ⍴⎕FNAMES
0 0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FNAMES FNAMES
</div>
