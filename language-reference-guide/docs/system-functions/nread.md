---
search:
  boost: 2
---

# <span>Read from Native File</span> `R←⎕NREAD Y`{{key}}

This function reads data from a tied native file. [`⎕NAPPEND`](nappend.md) and [`⎕NREPLACE`](nreplace.md) write data to it.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      ⎕NREAD ¯1 80 3 0
Jan
```

## Right Argument

`Y` is a simple integer vector of three or four items:

|Item|Content|
|----|-------|
|`⊃Y`|The [tie number](ntie.md#right-argument) of the file|
|`2⊃Y`|The [conversion code](#conversion-codes), which specifies how bytes become items of the result|
|`3⊃Y`|The number of items to read, or `¯1` to read to the end of the file|
|`4⊃Y` (optional)|The position of the first byte to read, counting from `0`, or `¯1` for the current position; the default is `¯1`|

Each read and write moves the current position of the file, which [`⎕NINFO`](ninfo.md) reports as property `8`, to the byte after the data. When a file is tied, its current position is `0`.

If fewer items remain in the file than `3⊃Y`, `⎕NREAD` reads the items that remain. Bytes at the end of the file that do not make up a whole item are not read.

Reading to the end of the file, or from the current position, is intended for regular files, not for pipes, FIFOs, or other special files.

<h3 class="example">Example</h3>

```apl
      ⎕NREAD ¯1 80 4
uary
      ⎕NREAD ¯1 80 ¯1 0
January
```

## Result

`R` is a simple vector of the items read, of the type that the conversion code specifies.

## Conversion Codes

The conversion code specifies the type of each item and the number of bytes that represent it:

|Code|Bytes per item|Type of item|
|----|--------------|------------|
|`11`|1/8|Boolean (eight items per byte)|
|`80`|1|Character, code point `0` to `255`|
|`83`|1|Integer, `¯128` to `127`|
|`160`|2|Character, code point `0` to `65535`|
|`163`|2|Integer, `¯32768` to `32767`|
|`320`|4|Character, any code point|
|`323`|4|Integer, `¯2147483648` to `2147483647`|
|`645`|8|64-bit binary floating-point number|
|`1287`|16|128-bit decimal floating-point number|
|`1289`|16|Complex number, as two 64-bit floating-point numbers|

Items of more than one byte are in the byte order of the processor. Any other conversion code signals `DOMAIN ERROR`.

<h3 class="example">Example</h3>

```apl
      ⎕NREAD ¯1 83 3 0
74 97 110
      ⎕NREAD ¯1 11 1 0
0 1 0 0 1 0 1 0
```

!!! Legacy "Legacy"
    Conversion code `82` reads each byte as the character of [`⎕AV`](av.md) that the [translate vector](nxlate.md) of the file maps onto it. It is retained for backwards compatibility with files written by the Classic Edition, which has code `82` instead of `80`, `160`, and `320`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NREAD NREAD
</div>
