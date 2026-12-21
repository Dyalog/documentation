---
search:
  boost: 2
---

# <span>Erase Component File</span> `{R}←X ⎕FERASE Y`{{key}}

This function erases a component file and unties it. `⎕FERASE` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 4.

<h2 class="example">Example</h2>

```apl
      'temp' ⎕FCREATE 1
      'temp' ⎕FERASE 1
      ⎕NEXISTS 'temp.dcf'
0
```

## Left Argument

`X` is the name that was used to tie the file, as [`⎕FNAMES`](fnames.md) reports it, as a character scalar or vector. Any other name signals `FILE NAME ERROR`, even one that refers to the same file. Under Microsoft Windows, the directory separators `/` and `\` are treated as the same.

<h3 class="example">Example</h3>

```apl
      'temp' ⎕FCREATE 1
      'temp.dcf' ⎕FERASE 1
FILE NAME ERROR: temp.dcf: File name mismatch
      'temp.dcf'⎕FERASE 1
                ∧
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

The file must be tied [exclusively](ftie.md), or `FILE ACCESS ERROR` is signalled.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

Because [`⎕FTIE`](ftie.md) returns the tie number when `⊃Y` is `0`, `X ⎕FERASE X ⎕FTIE 0` erases a file that is not tied.

<h3 class="example">Example</h3>

The file that the example under [Left Argument](#left-argument) creates is still tied:

```apl
      ⎕FUNTIE 1
      'temp' ⎕FERASE 'temp' ⎕FTIE 0
      ⎕NEXISTS 'temp.dcf'
0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FERASE FERASE
</div>
