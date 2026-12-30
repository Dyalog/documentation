---
search:
  boost: 2
---

# <span>Replace Native File Data</span> `{R}←X ⎕NREPLACE Y`{{key}}

This function writes data at a given position in a tied native file, replacing the data that is already there. [`⎕NAPPEND`](nappend.md) writes data at the end of the file.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      'JAN' ⎕NREPLACE ¯1 0
      ⎕NREAD ¯1 80 ¯1 0
JANuary
```

## Left Argument

`X` is the data to write, as a simple array whose items are either all characters or all numbers. The items of `,X` are written in order, each converted with the conversion code of the [right argument](#right-argument). If an item cannot be represented with the conversion code, `DOMAIN ERROR` is signalled, and nothing is written.

## Right Argument

`Y` is a simple integer vector of two or three items:

|Item|Content|
|----|-------|
|`Y[1]`|The [tie number](ntie.md#right-argument) of the file|
|`Y[2]`|The position of the first byte to write, counting from `0`, or `¯1` for the current position of the file, which [`⎕NINFO`](ninfo.md) reports as property `8`|
|`Y[3]` (optional)|The [conversion code](nread.md#conversion-codes)|

Data that reaches beyond the end of the file extends it. If the position is beyond the end of the file, the gap between the end of the file and the data is filled with zero bytes.

If the conversion code is omitted, characters are written with code `80`, and numbers with their internal type, which [`⎕DR`](dr.md) reports. Code `80` represents only the characters whose code points are less than `256`; code `160` or `320` writes the others. Booleans are written eight to a byte, with the last byte padded with zeros. Conversion code `82` writes each character as the byte that the [translate vector](nxlate.md) of the file maps it onto.

The file must be tied [with write access](ntie.md#mode); otherwise, `FILE ACCESS ERROR` is signalled.

## Result

`R` is the new current position of the file, just after the data written, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<h3 class="example">Example</h3>

```apl
      ⎕←'UARY' ⎕NREPLACE ¯1 3
7
      ⎕NREAD ¯1 80 ¯1 0
JANUARY
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NREPLACE NREPLACE
</div>
