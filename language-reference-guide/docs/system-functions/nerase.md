---
search:
  boost: 2
---

# <span>Erase Native File</span> `{R}←X ⎕NERASE Y`{{key}}

This function erases a tied native file and unties it. [`⎕NDELETE`](ndelete.md) deletes files that are not tied.

<h2 class="example">Example</h2>

```apl
      'temp.txt' ⎕NCREATE ¯1
      'temp.txt' ⎕NERASE ¯1
      ⎕NEXISTS 'temp.txt'
0
```

## Left Argument

`X` is the name that was used to tie the file, as [`⎕NNAMES`](nnames.md) reports it, as a character scalar or vector. Any other name signals `FILE NAME ERROR`, even one that refers to the same file.

<h3 class="example">Example</h3>

```apl
      './temp.txt' ⎕NCREATE ¯1
      'temp.txt' ⎕NERASE ¯1
FILE NAME ERROR: ./temp.txt: File name mismatch
      'temp.txt'⎕NERASE ¯1
                ∧
```

## Right Argument

`Y` is the [tie number](ntie.md#right-argument) of the file, as a simple integer scalar. If it is not the tie number of a tied file, `FILE TIE ERROR` is signalled.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<h3 class="example">Example</h3>

```apl
      ⎕←'./temp.txt' ⎕NERASE ¯1
¯1
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NERASE NERASE
</div>
