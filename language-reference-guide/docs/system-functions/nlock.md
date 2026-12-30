---
search:
  boost: 2
---

# <span>Lock Native File</span> `{R}←X ⎕NLOCK Y`{{key}}

This function locks or unlocks a region of a tied native file, which lets processes that share the file coordinate their updates.

A write lock is exclusive and a read lock is shared: each byte of a file is unlocked, write-locked by one process, or read-locked by any number of processes. A request for a lock that conflicts with a lock that another process holds waits until the region is available.

<h2 class="example">Example</h2>

```apl
      'sales.txt' ⎕NCREATE ¯1
      'January' ⎕NAPPEND ¯1
      2 ⎕NLOCK ¯1
      'JAN' ⎕NREPLACE ¯1 0
      0 ⎕NLOCK ¯1
```

## Left Argument

`X` is a simple integer scalar or vector:

|Item|Content|
|----|-------|
|`⊃X`|The type of request|
|`2⊃X` (optional)|The timeout, in whole seconds; the default is to wait indefinitely|

|Type|Request|
|----|-------|
|`0`|Unlock the region|
|`1`|Read-lock (share) the region|
|`2`|Write-lock (exclusive) the region|

If a lock cannot be acquired within the timeout, the request is abandoned and [`TIMEOUT`](../../programming-reference-guide/error-messages/timeout.md) is signalled. A timeout of `0` signals `TIMEOUT` at once if the region is not available.

<h3 class="example">Example</h3>

```apl
      2 10 ⎕NLOCK ¯1        ⍝ write-lock, waiting at most 10 seconds
      1 ⎕NLOCK ¯1           ⍝ read-lock
```

!!! Hint "Hints and Recommendations"
    A request without a timeout can wait indefinitely, and an interrupt does not free it. Give a timeout, and trap `TIMEOUT` with its error number, `1006`. A trap for error number `0` (any error from `1` to `999`) does not catch it, but one for `1000` (any error from `1001` to `1008`) does.

## Right Argument

`Y` is a simple integer scalar or vector:

|Item|Content|
|----|-------|
|`⊃Y`|The [tie number](ntie.md#right-argument) of the file|
|`2⊃Y` (optional)|The position of the first byte of the region, counting from `0`; the default is `0`|
|`3⊃Y` (optional)|The number of bytes in the region; the default is the largest possible size of a file|

A region can extend beyond the end of the file, which lets a process lock the bytes that it is about to append.

<h3 class="example">Example</h3>

```apl
      0 ⎕NLOCK ¯1
      2 ⎕NLOCK ¯1 2 3       ⍝ write-lock bytes 2, 3, and 4
      0 ⎕NLOCK ¯1 2 3
```

## Result

`R` is `Y`, and is [shy](../../programming-reference-guide/introduction/results.md#shy-results). It can be the right argument of a later `0 ⎕NLOCK` that unlocks the region.

<h3 class="example">Example</h3>

```apl
      ⎕←region←2 ⎕NLOCK ¯1,⎕NSIZE ¯1
¯1 7
      'February' ⎕NAPPEND ¯1
      0 ⎕NLOCK region
```

## Locks and Files

Locking or unlocking a region takes the same time whatever its size. [`⎕NUNTIE`](nuntie-untie.md) removes all the locks on a file.

`⎕NLOCK` passes on the locking of the file system without standardising it, and file servers implement locks in different ways. If the operating system has insufficient resources for a lock, `LIMIT ERROR` is signalled.

!!! unix "Dyalog on Unix"
    Locks are advisory: a lock stops other processes from acquiring conflicting locks, but not from reading or writing the region. A read lock needs a tie [with read access](ntie.md#mode) and a write lock needs a tie with write access; otherwise, `DOMAIN ERROR` is signalled. Unlocking bytes that are not locked has no effect. If the operating system detects that a request would cause a deadlock, `DOMAIN ERROR` is signalled.

!!! windows "Dyalog on Microsoft Windows"
    Locks are mandatory: other processes cannot write to a locked region, or read from a write-locked one, and an attempt to do so signals `FILE ACCESS ERROR`. Either type of lock works with a tie of any access. Unlocking a region that contains bytes that are not locked signals `DOMAIN ERROR`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NLOCK NLOCK
</div>
