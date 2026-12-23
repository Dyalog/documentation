---
search:
  boost: 2
---

# <span>Drop Components</span> `{R}←⎕FDROP Y`{{key}}

This function removes components from the beginning or the end of a component file. `⎕FDROP` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 32.

<h2 class="example">Example</h2>

The first two elements of the result of [`⎕FSIZE`](fsize.md) are the number of the first component and the number of the next component to be appended:

```apl
      'sales' ⎕FCREATE 1
      'Jan' 'Feb' 'Mar' 'Apr' ⎕FAPPEND¨1
      ⎕FDROP 1 1
      2↑⎕FSIZE 1
2 5
```

## Right Argument

`Y` is a simple integer vector:

|Element|Content|
|-------|-------|
|`Y[1]`|The [tie number](../../programming-reference-guide/component-files/component-files.md#tie-numbers) of the file|
|`Y[2]`|The number of components to drop, from the beginning of the file if it is positive, and from the end if it is negative|
|`Y[3]` (optional)|The [passnumber](../../programming-reference-guide/component-files/component-files.md#file-access-control); the default is `0`|

If the file has fewer than `|Y[2]` components, `FILE INDEX ERROR` is signalled, and no components are dropped.

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) vector of the numbers of the dropped components.

<h3 class="example">Example</h3>

```apl
      ⎕←⎕FDROP 1 ¯2
3 4
```

## Component Numbers

The other components keep their numbers. Because components can be dropped only from the beginning or the end, the component numbers in the file stay consecutive.

When components are dropped from the end, the next component that [`⎕FAPPEND`](fappend.md) writes takes the number of the first component that was dropped.

Dropping components does not make the file smaller. [Monadic `⎕FRESIZE`](fresize.md) compacts the file and releases the space.

<h3 class="example">Example</h3>

```apl
      ⎕←'March' ⎕FAPPEND 1
3
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FDROP FDROP
</div>
