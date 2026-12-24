---
search:
  boost: 2
---

# <span>Read File Access Matrix</span> `R←⎕FRDAC Y`{{key}}

This function reports the access matrix of a component file. `⎕FRDAC` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 4096.

<h2 class="example">Example</h2>

```apl
      'sales' ⎕FCREATE 1
      [   0  1  0
       1001 ¯1 42] ⎕FSTAC 1
      ⎕FRDAC 1
   0  1  0
1001 ¯1 42
```

## Right Argument

`Y` is a simple integer scalar or vector:

|Element|Content|
|-------|-------|
|`⊃Y`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`2⊃Y` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

## Result

`R` is the access matrix, a simple integer matrix with three columns. Each row allows a user, or all users, to perform a set of operations after tying the file with a passnumber:

|Column|Content|
|------|-------|
|`R[;1]`|The [user number](../../programming-reference-guide/component-files/component-files.md#user-number), or `0` for all users|
|`R[;2]`|The [permission code](../../programming-reference-guide/component-files/component-files.md#permission-code) of the operations, or `¯1` for all operations|
|`R[;3]`|The passnumber, or `0` for none|

A file whose access matrix has not been set with [`⎕FSTAC`](fstac.md) has one with no rows.

<h3 class="example">Example</h3>

```apl
      'budget' ⎕FCREATE 2
      ⍴⎕FRDAC 2
0 3
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FRDAC FRDAC
</div>
