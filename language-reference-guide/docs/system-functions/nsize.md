---
search:
  boost: 2
---

# <span>Native File Size</span> `R←⎕NSIZE Y`{{key}}

This function reports the size of a tied native file, and [`⎕NRESIZE`](nresize.md) changes it. [`⎕NINFO`](ninfo.md) also reports the sizes of files that are not tied.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      ⎕NSIZE ¯1
7
```

## Right Argument

`Y` is the [tie number](ntie.md#right-argument) of the file, as a simple integer scalar.

## Result

`R` is the size of the file in bytes.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NSIZE NSIZE
</div>
