---
search:
  boost: 2
---

# <span>Resize Native File</span> `{R}←X ⎕NRESIZE Y`{{key}}

This function changes the size of a tied native file, which [`⎕NSIZE`](nsize.md) reports.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      3 ⎕NRESIZE ¯1
      ⎕NREAD ¯1 80 ¯1 0
Jan
```

## Left Argument

`X` is the new size of the file in bytes, as a simple integer scalar that is not negative. If `X` is less than the size of the file, the file is truncated. If `X` is greater, the file is extended, and the content of the added bytes is not defined.

## Right Argument

`Y` is the [tie number](ntie.md#right-argument) of the file, as a simple integer scalar. The file must be tied [with write access](ntie.md#mode); otherwise, `FILE ACCESS ERROR` is signalled.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<h3 class="example">Example</h3>

```apl
      ⎕←5 ⎕NRESIZE ¯1
¯1
      ⎕NSIZE ¯1
5
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NRESIZE NRESIZE
</div>
