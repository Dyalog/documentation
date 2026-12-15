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

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is the length of the pause in seconds, as a numeric scalar. `R` can be slightly less than `Y`, and can be much more if all threads are paused, as described under [Threads](#threads).

## Interrupts

A weak or strong interrupt ends the pause early, and `R` is then the length of the pause until the interrupt. The interrupt then has its usual effect. For example, after a weak interrupt, a defined function that called `⎕DL` is suspended at the start of its next line.

## Threads

`⎕DL` pauses only the thread that calls it, and other threads run in the meantime.

Some activities pause all threads, and a paused thread cannot resume until they end, however long that takes. For example, all threads are paused while the Session waits for input to [`⎕`](evaluated-input-output.md) or [`⍞`](character-input-output.md), and while you interact with some parts of the IDE, such as the menu bar.

<h3 class="example">Examples</h3>

Each of these threads, started with _spawn_ ([`&`](../primitive-operators/spawn.md)), pauses for a time proportional to its argument before it displays the argument. The threads, therefore, display their arguments in ascending order, while [`⎕TSYNC`](tsync.md) waits for all of them and returns their results in the order of the threads:

```apl
      ⎕←⎕TSYNC {⎕←⍵⊣⎕DL ⍵÷10}&¨3 1 2
1
2
3
3 1 2
```

This thread asks for a pause of 5 seconds, but the Session then waits for input to `⎕` for longer, and the thread cannot resume until the input has been entered:

```apl
      {⎕←⎕DL ⍵}&5
      ⎕
⎕:
      'waited for a while before entering this'
waited for a while before entering this
21.5067155
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕DL DL
</div>
