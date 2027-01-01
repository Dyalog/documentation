---
search:
  boost: 2
---

# <span>Component File History</span> `R←⎕FHIST Y`{{key}}

This function reports when a component file was created and last changed, and by which users. `⎕FHIST` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 16384.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      ⎕FHIST 1
1000 1.078835746E11
   0 0.000000000E0
1000 1.078835746E11
   0 0.000000000E0
1000 1.078835746E11
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

## Result

`R` is a numeric matrix with five rows and two columns. Each row is an event:

|Row|Event|
|---|-----|
|`R[1;]`|The creation of the file|
|`R[2;]`|Unused, and always `0 0`|
|`R[3;]`|The last change to the [access matrix](fstac.md), or the creation of the file if there is none|
|`R[4;]`|Unused, and always `0 0`|
|`R[5;]`|The last update by [`⎕FAPPEND`](fappend.md), [`⎕FREPLACE`](freplace.md), or [`⎕FDROP`](fdrop.md), or the creation of the file if there is none|

Other operations, such as [`⎕FREAD`](fread.md), [`⎕FRENAME`](frename.md), [`⎕FRESIZE`](fresize.md), and [`⎕FPROPS`](fprops.md), are not recorded. A copy that [`⎕FCOPY`](fcopy.md) makes has its own history, which starts at the time of the copy.

`R[;1]` is the [user number](../../programming-reference-guide/component-files/component-files.md#user-number) of the user who caused the event, and `R[;2]` is its time, in 60ths of a second since 1970-01-01 00:00 UTC.

<h3 class="example">Example</h3>

[`⎕DT`](dt.md) code `2` is the time format of `R[;2]`:

```apl
      h←⎕FHIST 1
      h[;1],⍪2 'YYYY-MM-DD hh:mm' ⎕DT h[;2]
┌────┬────────────────┐
│1000│2026-12-23 20:59│
├────┼────────────────┤
│0   │1970-01-01 00:00│
├────┼────────────────┤
│1000│2026-12-23 20:59│
├────┼────────────────┤
│0   │1970-01-01 00:00│
├────┼────────────────┤
│1000│2026-12-23 20:59│
└────┴────────────────┘
```

## Files without Journaling and Checksums

A file that has both journaling and checksums disabled records no history, and `R` is all zeros. Versions of Dyalog before 21.0 can create such files. If [`⎕FPROPS`](fprops.md) enables journaling or checksums for such a file, recording starts, and the rows for the creation, the access matrix, and updates give the time of that `⎕FPROPS` operation.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FHIST FHIST
</div>
