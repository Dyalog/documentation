---
search:
  boost: 2
---

# <span>Append to Native File</span> `{R}←X ⎕NAPPEND Y`{{key}}

This function writes data at the end of a tied native file. [`⎕NREPLACE`](nreplace.md) writes data at a given position.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      ⎕NREAD ¯1 80 ¯1 0
January
```

## Left Argument

`X` is the data to write, as a simple array whose items are either all characters or all numbers. The items of `,X` are written in order, each converted with the conversion code of the [right argument](#right-argument). If an item cannot be represented with the conversion code, `DOMAIN ERROR` is signalled, and nothing is written.

<h3 class="example">Example</h3>

```apl
      'ταβέρνα' ⎕NAPPEND ¯1
DOMAIN ERROR: Left argument array could not be converted to the requested type
      'ταβέρνα'⎕NAPPEND ¯1
               ∧
      'ταβέρνα' ⎕NAPPEND ¯1 160
      ⎕NREAD ¯1 160 7 7
ταβέρνα
```

!!! Hint "Hints and Recommendations"
    [`⎕NPUT`](nput.md) writes text files more simply, including line endings and character encodings.

## Right Argument

`Y` is a simple integer scalar or vector:

|Item|Content|
|----|-------|
|`⊃Y`|The [tie number](ntie.md#right-argument) of the file|
|`Y[2]` (optional)|The [conversion code](nread.md#conversion-codes)|

If the conversion code is omitted, characters are written with code `80`, and numbers with their internal type, which [`⎕DR`](dr.md) reports. Code `80` represents only the characters whose code points are less than `256`; code `160` or `320` writes the others. Booleans are written eight to a byte, with the last byte padded with zeros. Conversion code `82` writes each character as the byte that the [translate vector](nxlate.md) of the file maps it onto.

The file must be tied with write access (see [mode](ntie.md#mode)); otherwise, `FILE ACCESS ERROR` is signalled.

<h3 class="example">Example</h3>

```apl
      'numbers.bin' ⎕NCREATE ¯2
      1 2 3 ⎕NAPPEND ¯2
      1000 ⎕NAPPEND ¯2
      ⎕NSIZE ¯2
5
      ⎕NREAD ¯2 83 ¯1 0
1 2 3 ¯24 3
```

## Result

`R` is the new current position of the file, just after the data written, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<h3 class="example">Example</h3>

```apl
      ⎕←'February' ⎕NAPPEND ¯1
29
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NAPPEND NAPPEND
</div>
