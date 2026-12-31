---
search:
  boost: 2
---

# <span>Write Text File</span> `{R}←X ⎕NPUT Y`{{key}}

This function writes character data to a text file, in a given encoding and with a given line separator. [`⎕NGET`](nget.md) reads text files.

<h2 class="example">Example</h2>

```apl
      ⎕←(⊂'January' 'February' 'March') ⎕NPUT 'months.txt'
23
```

## Left Argument

`X` is the content to write, on its own or as the first of up to three items:

|Item|Content|
|----|-------|
|`⊃⊆X`|The content to write|
|`2⊃X` (optional)|The [file encoding](#file-encodings), or `''` for the default, which is `'UTF-8-NOBOM'`|
|`3⊃X` (optional)|The line separator, or `⍬` for the default, which is `13 10` under Microsoft Windows and `10` on other platforms|

The content is one of these arrays:

- a simple character vector or scalar, whose line separators are treated as the [`NEOL`](#variant-option-neol) variant option specifies
- a vector of character vectors, each of which is a line
- a character matrix, each row of which is a line

Any other content signals `DOMAIN ERROR`.

`⎕NPUT` removes the trailing blanks from each row of a matrix: columns at the right that are blank in every row are not written, and a row of blanks is written as an empty line. A simple vector and the items of a vector of lines keep their trailing blanks.

<h3 class="example">Example</h3>

```apl
      (3 6⍴'Jan   Feb         ') ⎕NPUT 'short.txt'
      ≢¨⊃⎕NGET 'short.txt' 1
3 3 0
```

When `X` is a vector of character vectors, its items are the content, the file encoding, and the line separator, not lines. To write a vector of lines, enclose it.

<h3 class="example">Example</h3>

```apl
      'January' 'February' ⎕NPUT 'two.txt'
DOMAIN ERROR: Invalid file encoding type
      'January' 'February'⎕NPUT'two.txt'
                          ∧
      (⊂'January' 'February') ⎕NPUT 'two.txt'
```

The line separator is one of the [newline characters](nget.md#Line_Separators): `13`, `10`, `13 10`, or `133`. Any other value signals `DOMAIN ERROR`. `⎕NPUT` writes the line separator at the end of each line of a vector of lines or a matrix, and at the end of a simple vector that does not already end with a line separator, so that a file that is not empty ends with a line separator, as each line of a POSIX text file does. The [`NEOL`](#variant-option-neol) variant option can omit it from the end of a simple vector.

An item of a vector of lines, or a row of a matrix, can itself contain line separators. `NEOL` specifies whether they are replaced, and `⎕NPUT` still writes the line separator at the end of the item; an item that ends with a line separator is therefore followed by an empty line.

The result of [`⎕NGET`](nget.md) is a suitable left argument for `⎕NPUT`. Changing its content and writing it back keeps the encoding and the line separator of the file.

<h3 class="example">Example</h3>

```apl
      ('January' 'UTF-16LE' (13 10)) ⎕NPUT 'dos.txt'
      text←⎕NGET 'dos.txt'
      (⊃text),←'February'
      text ⎕NPUT 'dos.txt' 1
      ⎕NGET 'dos.txt' 1
  January  February   UTF-16LE-BOM  13 10 
```

!!! Warning "Warning"
    Writing the result of `⎕NGET` back with `⎕NPUT` does not always reproduce the file. Every line separator is written as the first newline character of the file, so a file that mixes line separators (for example, carriage return and line feed in some lines and line feed alone in others) is written with one kind only, and so are vertical tabs, form feeds, and the Unicode line and paragraph separators. A file that does not end with a line separator gains one, and a matrix loses the trailing blanks of its rows.

## Right Argument

`Y` is the name of the file as a character vector, on its own or as the first of two items:

|Item|Content|
|----|-------|
|`⊃⊆Y`|The name of the file|
|`2⊃Y` (optional)|What `⎕NPUT` does if the file exists|

If the file does not exist, `⎕NPUT` creates it. If the file exists, `2⊃Y` specifies what happens:

|Value|Effect|
|-----|------|
|`0`<br><small>(default)</small>|`FILE NAME ERROR` is signalled, and the file is unchanged|
|`1`|The content replaces the file|
|`2`|The content is appended to the file|

Appending to a file that is not empty writes no BOM, whatever the file encoding, and does not check that the file uses the same encoding.

<h3 class="example">Example</h3>

```apl
      (⊂'April' 'May') ⎕NPUT 'months.txt' 2
      ⊃⎕NGET 'months.txt' 1
 January  February  March  April  May 
```

!!! Warning "Warning"
    If two or more processes write to the same file with `⎕NPUT`, the outcome is not defined. In particular, appending is not guaranteed to be atomic: the text that each process appends can be incomplete or interleaved with the text of another.

## Result

`R` is the number of bytes written, including any BOM, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<h3 class="example">Example</h3>

```apl
      ⎕←('hi' 'UTF-8-BOM') ⎕NPUT 'bom.txt'
6
```

## Variant Options

`⎕NPUT` supports one variant option, `NEOL`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator, summarised in [](#variantoptionsfornput), and described in detail beneath it. There is no principal option.

Table: Variant options for `⎕NPUT` { #variantoptionsfornput }

|Variant Option|Value|Effect|
|---|:---:|---|
|[`NEOL`](#variant-option-neol)|`¯1`|Line separators in the content are written as they are, and none is added at the end of a simple vector|
||`0`|Line separators in the content are written as they are|
||`1`<br><small>(default)</small>|Each line feed that does not follow a carriage return is replaced by the line separator|
|_-  -_|`2`|Each line separator in the content is replaced by the line separator|

### Variant Option: `NEOL`

The `NEOL` variant option specifies how `⎕NPUT` treats the line separators within the content: in a simple vector, in each item of a vector of lines, and in each row of a matrix. Its value is `¯1`, `0`, `1`, or `2`. The default is `1`.

With `NEOL` set to `1`, a carriage return followed by a line feed is written as it is. With `NEOL` set to `2`, every [line separator](nget.md#Line_Separators) is replaced, including vertical tabs, form feeds, and the Unicode line and paragraph separators. With `NEOL` set to `¯1`, a simple vector is written as it is, without a line separator at the end; the lines of a vector of lines or a matrix still end with one.

<h4 class="example">Example</h4>

```apl
      (CR LF)←⎕UCS 13 10
      text←'a',LF,'b',CR,'c',CR,LF,'d'
      (text 'UTF-8' (13 10)) ⎕NPUT 'neol.txt'
      83 ¯1 ⎕MAP 'neol.txt'
97 13 10 98 13 99 13 10 100 13 10
      (text 'UTF-8' (13 10))(⎕NPUT⍠'NEOL' 0)'neol.txt' 1
      83 ¯1 ⎕MAP 'neol.txt'
97 10 98 13 99 13 10 100 13 10
      (text 'UTF-8' (13 10))(⎕NPUT⍠'NEOL' 2)'neol.txt' 1
      83 ¯1 ⎕MAP 'neol.txt'
97 13 10 98 13 10 99 13 10 100 13 10
      (text 'UTF-8' (13 10))(⎕NPUT⍠'NEOL' ¯1)'neol.txt' 1
      83 ¯1 ⎕MAP 'neol.txt'
97 10 98 13 99 13 10 100
```

## File Encodings

<!-- This section is also on csv.md, nget.md, r.md, and shell.md, adapted to each page. A change here might be needed there too. -->

A file encoding is either the name of an encoding or a byte map.

The name of an encoding is one of these character vectors, which are case-sensitive:

|Name|Encoding|
|----|--------|
|`'UTF-8'`|UTF-8|
|`'UTF-16LE'`|UTF-16, little-endian|
|`'UTF-16BE'`|UTF-16, big-endian|
|`'UTF-16'`|UTF-16, with the endianness of the platform, which is big-endian under AIX, and little-endian on all other platforms|
|`'UTF-32LE'`|UTF-32, little-endian|
|`'UTF-32BE'`|UTF-32, big-endian|
|`'UTF-32'`|UTF-32, with the endianness of the platform, which is big-endian under AIX, and little-endian on all other platforms|
|`'ASCII'`|7-bit ASCII|
|`'Windows-1252'`|8-bit Windows-1252|
|`'ANSI'`|8-bit Windows-1252, the same as `'Windows-1252'`|

A UTF name can end in `-BOM` or `-NOBOM`, as in `'UTF-8-BOM'`, to say whether the text starts with a byte order mark (BOM). Without either, UTF-8 text has no BOM, and UTF-16 and UTF-32 text has one.

A byte map is a numeric vector of 256 items, one for each byte value from `0` to `255` in order. Each item is the code point of the character that the byte represents, or `¯1` if the byte represents no character. Apart from `¯1`, no code point can appear more than once.

A character that the file encoding cannot represent signals `TRANSLATION ERROR`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NPUT NPUT
</div>
