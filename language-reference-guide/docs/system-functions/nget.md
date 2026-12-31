---
search:
  boost: 2
---

# <span>Read Text File</span> `R←{X} ⎕NGET Y`{{key}}

This function reads a text file, and reports the encoding and the line separator that the file uses. [`⎕NPUT`](nput.md) writes text files.

<h2 class="example">Example</h2>

```apl
      (⊂'January' 'February' 'March') ⎕NPUT 'months.txt'
      ⎕NGET 'months.txt' 1
  January  February  March   UTF-8-NOBOM  10 
```

## Right Argument

`Y` is the name of the file as a character vector, on its own or as the first of two items:

|Item|Content|
|----|-------|
|`⊃⊆Y`|The name of the file|
|`2⊃Y` (optional)|The form of the content in the [result](#result)|

The form of the content is one of these values:

|Value|Content|
|-----|-------|
|`0`<br><small>(default)</small>|A simple character vector, with a line feed at the end of each line|
|`1`|A vector of character vectors, one for each line, without line separators|
|`2`|A character matrix, one row for each line, without line separators, padded with blanks|

Lines keep their trailing blanks. A matrix has as many columns as the longest line has characters, trailing blanks included, and shorter lines are padded with blanks.

If the file does not exist, `FILE NAME ERROR` is signalled.

<h3 class="example">Example</h3>

```apl
      ⊃⎕NGET 'months.txt' 2
January 
February
March   
```

## Left Argument

`X` is the [file encoding](#file-encodings) of the file. If the file starts with a byte order mark (BOM), the BOM determines the encoding, whatever `X` is. Otherwise, `X` determines it, or, if `X` is omitted, `⎕NGET` examines the file to decide its encoding: it recognises UTF-8, UTF-16, and UTF-32 text, and reads any other file as Windows-1252.

<h3 class="example">Example</h3>

```apl
      ('café' 'Windows-1252') ⎕NPUT 'menu.txt'
      2⊃⎕NGET 'menu.txt'
Windows-1252
      'UTF-8' ⎕NGET 'menu.txt'
TRANSLATION ERROR: Unable to decode the file
      'UTF-8'⎕NGET'menu.txt'
             ∧
```

## Result

`R` is a vector of three items:

|Item|Content|
|----|-------|
|`1⊃R`|The content of the file, in the form that `2⊃Y` specifies|
|`2⊃R`|The file encoding that `⎕NGET` read the file with. A UTF name includes the endianness (except for UTF-8), and ends in `-BOM` or `-NOBOM` according to whether the file starts with a BOM, as in `'UTF-16LE-BOM'`. If `X` is a byte map, `2⊃R` is that byte map.|
|`3⊃R`|The first of the [newline characters](#line-separators) in the file, as a numeric vector, or `⍬` if the file has none|

`R` is a suitable left argument for [`⎕NPUT`](nput.md), which writes text in the encoding and with the line separator that `R` specifies.

!!! Warning "Warning"
    Writing the result of `⎕NGET` back with `⎕NPUT` does not always reproduce the file. Every line separator is written as `3⊃R`, so a file that mixes line separators (for example, carriage return and line feed in some lines and line feed alone in others) is written with one kind only, and so are vertical tabs, form feeds, and the Unicode line and paragraph separators. A file that does not end with a line separator gains one, and a matrix loses the trailing blanks of its rows.

<h3 class="example">Example</h3>

```apl
      ('January',(⎕UCS 13 10),'February') ⎕NPUT 'dos.txt'
      1↓⎕NGET 'dos.txt'
 UTF-8-NOBOM  13 10 
```

## Line Separators

When `2⊃Y` is `0`, `⎕NGET` replaces each line separator in the file with a line feed (`⎕UCS 10`). It also adds a line feed at the end of a file that is not empty and does not end with a line separator, so that each line ends with one, as each line of a POSIX text file does. When `2⊃Y` is `1` or `2`, `⎕NGET` splits the content into lines at the line separators, and removes them; a line separator at the end of the file does not start another line.

These are the line separators. A carriage return followed by a line feed is one line separator.

Table: Line Separators { #Line_Separators }

|Value|Code|Description|
|-----|----|-----------|
|newline characters|||
|`13`|`CR`|Carriage Return (U+000D)|
|`10`|`LF`|Line Feed (U+000A)|
|`13 10`|`CRLF`|Carriage Return followed by Line Feed|
|`133`|`NEL`|New Line (U+0085)|
|other line separator characters|||
|`11`|`VT`|Vertical Tab (U+000B)|
|`12`|`FF`|Form Feed (U+000C)|
|`8232`|`LS`|Line Separator (U+2028)|
|`8233`|`PS`|Paragraph Separator (U+2029)|

<h3 class="example">Example</h3>

```apl
      ('ab',(⎕UCS 13),'cd',(⎕UCS 11),'ef') ⎕NPUT 'mixed.txt'
      ⎕NGET 'mixed.txt' 1
  ab  cd  ef   UTF-8-NOBOM  13 
```

!!! Legacy "Legacy"
    In the Classic Edition, the line feed that replaces each line separator when `2⊃Y` is `0` must be in [`⎕AVU`](avu.md); otherwise, `TRANSLATION ERROR` is signalled.

## File Encodings

<!-- This section is also on csv.md, nput.md, r.md, and shell.md, adapted to each page. A change here might be needed there too. -->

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

A UTF name can end in `-BOM` or `-NOBOM`, as in `'UTF-8-BOM'`. When reading, this makes no difference.

A byte map is a numeric vector of 256 items, one for each byte value from `0` to `255` in order. Each item is the code point of the character that the byte represents, or `¯1` if the byte represents no character. Apart from `¯1`, no code point can appear more than once.

Bytes that are not valid in the file encoding signal `TRANSLATION ERROR`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NGET NGET
</div>
