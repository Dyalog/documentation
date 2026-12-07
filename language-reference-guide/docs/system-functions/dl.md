---
search:
  boost: 2
---

# <span>Delay</span> `{R}←⎕DL Y`{{key}}

This function pauses the thread that calls it for approximately `Y` seconds.

<h2 class="example">Example</h2>

```apl
      ⎕←⎕DL 0.5
0.500013
```

## Right Argument

`Y` is a non-negative number, as a simple scalar or a one-element array of any rank. A negative number or a value that is not a number signals `DOMAIN ERROR`, and an array that does not have exactly one element signals `LENGTH ERROR`.

## Result

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is the length of the pause in seconds, as a numeric scalar. `R` can be slightly more or less than `Y`.

## Interrupts

A weak or strong interrupt ends the pause early, and `R` is then the length of the pause until the interrupt. The interrupt then has its usual effect. For example, after a weak interrupt, a defined function that called `⎕DL` is suspended at the start of its next line.

## Threads

`⎕DL` pauses only the thread that calls it, and other threads run in the meantime.

<h3 class="example">Example</h3>

Each of these threads, started with _spawn_ ([`&`](../primitive-operators/spawn.md)), pauses for a time proportional to its argument before it displays the argument. The threads, therefore, display their arguments in ascending order, and [`⎕TSYNC`](tsync.md) waits for all of them:

```apl
      ⎕TSYNC {⎕←⍵⊣⎕DL ⍵÷10}&¨3 1 2
1
2
3
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕DL DL
</div>
