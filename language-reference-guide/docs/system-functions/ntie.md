---
search:
  boost: 2
---

# <span>Tie Native File</span> `{R}←X ⎕NTIE Y`{{key}}

This function ties a native file that [exists](nexists.md), which makes it available to the other native file functions through its tie number until [`⎕NUNTIE`](nuntie-untie.md) unties it. [`⎕NCREATE`](ncreate.md) creates and ties a new file.

<h2 class="example">Example</h2>

```apl
      'January' ⎕NPUT 'sales.txt'
      'sales.txt' ⎕NTIE ¯1
      ⎕NREAD ¯1 80 7 0
January
```

## Left Argument

`X` is the name of the file, as a character scalar or vector. The name follows the conventions of the operating system, and can be a relative or absolute path. If the file does not exist, `FILE NAME ERROR` is signalled.

If a file is tied with the name `X`, `⎕NTIE` re-ties it instead of tying it again. The file keeps its tie number if `⊃Y` is `0`, and otherwise takes the tie number `⊃Y`. Re-tying a file can change its [mode](#mode). A different name for the same file, such as `./sales.txt` for `sales.txt`, gives a separate tie.

<h3 class="example">Example</h3>

```apl
      'sales.txt' ⎕NTIE ¯7
      ⎕NNUMS
¯7
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The tie number, from `¯1` to `¯2147483648`, or `0`|
|`Y[2]` (optional)|The [mode](#mode)|

If `⊃Y` is `0`, the system allocates the available tie number closest to zero. Otherwise, `⊃Y` must not be the tie number of another tied file, or `FILE TIE ERROR` is signalled.

### Mode

The mode is the sum of two codes. The first code is the access that the tie needs, which other ties of the file must allow:

|Code|Access needed|
|---|---|
|`0`|Read|
|`1`|Write|
|`2`|Read and write|

The second code is the access that the tie allows later ties of the file to have:

|Code|Access allowed|
|---|---|
|`16`|None (exclusive)|
|`32`|Read|
|`48`|Write|
|`64`|Read and write|

If the mode has no second code, later ties are allowed no access, as with `16`. A mode that is not such a sum signals `DOMAIN ERROR`.

If `Y[2]` is omitted, the file is tied with mode `66` (read and write, allowing later ties to read and write) if that is possible, and otherwise with mode `64` (read only, allowing later ties to read and write).

If the file cannot be tied with the mode, for example because the user does not have write permission for it, or because another tie does not allow the access, `FILE ACCESS ERROR` is signalled. Reading from or writing to a file without the access to do so also signals `FILE ACCESS ERROR`.

<h4 class="example">Example</h4>

```apl
      'sales.txt' ⎕NTIE ¯1 0
      'February' ⎕NAPPEND ¯1
FILE ACCESS ERROR: sales.txt: Unable to write to file ("Bad file descriptor")
      'February'⎕NAPPEND ¯1
                ∧
```

!!! unix "Dyalog on Unix"
    Only the first code has an effect, and it is passed to the `open(2)` system call as the access mode. A tie does not restrict other ties, but [`⎕NLOCK`](nlock.md) can lock a file, or regions of it, on all platforms.

## Result

`R` is the tie number of the file, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results) unless `⊃Y` is `0`.

<h3 class="example">Example</h3>

```apl
      ⎕NUNTIE ¯1
      'sales.txt' ⎕NTIE 0
¯1
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NTIE NTIE
</div>
