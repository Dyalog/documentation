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
|`Y[1]`|The [tie number](ntie.md#right-argument) of the file|
|`Y[2]`|The [conversion code](#conversion-codes), which specifies how bytes become items of the result|
|`Y[3]`|The number of items to read (with conversion code `11`, the number of bytes, each giving eight items), or `¯1` to read to the end of the file|
|`Y[4]` (optional)|The position of the first byte to read, counting from `0`, or `¯1` for the current position; the default is `¯1`|

Each read and write moves the current position of the file, which [`⎕NINFO`](ninfo.md) reports as property `8`, to the byte after the data. When a file is tied, its current position is `0`.

If fewer items remain in the file than `Y[3]` specifies, `⎕NREAD` reads the items that remain. Bytes at the end of the file that do not make up a whole item are not read.

!!! unix "Dyalog on Unix"
    From a pipe or a FIFO, `⎕NREAD` waits until the items requested arrive or the writer closes it, and a count of `¯1` reads only the data that is already waiting. From a device, such as `/dev/urandom`, a count of `¯1` reads nothing.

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

The conversion code specifies the type of each item and the number of bits that represent it, using the data types that [`⎕DR`](data-representation-monadic.md) reports:

|Code|Bits per item|Type of item|
|---:|---:|---|
|`11`|1|Boolean|
|`80`|8|Character, code point `0` to `255`|
|`83`|8|Integer, `¯128` to `127`|
|`160`|16|Character, code point `0` to `65535`|
|`163`|16|Integer, `¯32768` to `32767`|
|`320`|32|Character, any code point|
|`323`|32|Integer, `¯2147483648` to `2147483647`|
|`645`|64|Binary floating-point number|
|`1287`|128|Decimal floating-point number|
|`1289`|128|Complex number, as two 64-bit binary floating-point numbers|

Items of more than one byte are in the byte order of the processor. Any other conversion code signals `DOMAIN ERROR`.

<h3 class="example">Example</h3>

```apl
      ⎕NREAD ¯1 83 3 0
74 97 110
      ⎕NREAD ¯1 11 1 0
0 1 0 0 1 0 1 0
```

!!! Hint "Hints and Recommendations"
    `⊃83 ⎕DR 256` is `0` if the processor is little-endian, with the least significant byte first, and `1` if it is big-endian.

!!! Legacy "Legacy"
    Conversion code `82` reads each byte as the character of [`⎕AV`](av.md) that the [translate vector](nxlate.md) of the file maps onto it. It is retained for backwards compatibility with files written by the Classic Edition, which has code `82` instead of `80`, `160`, and `320`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NREAD NREAD
</div>
