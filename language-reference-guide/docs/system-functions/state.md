---
search:
  boost: 2
---

# <span>Query Name State</span> `R←⎕STATE Y`{{key}}

This function reports which levels of the [state indicator](../system-commands/si.md) localise a name, and the values that the localisations hide.

<h2 class="example">Example</h2>

```apl
      ∇ R←Outer;A
        A←1
        R←Middle
      ∇
      ∇ R←Middle;A
        A←'Hello'
        R←Inner
      ∇
      ∇ R←Inner;A
        A←100
        R←⎕STATE 'A'
      ∇
      Outer
 1 1 1  0 0 0  2 2 0   Hello  1
```

## Right Argument

`Y` is a name, as a character vector or scalar. It can be the name of a system variable, such as `⎕IO`.

## Result

`R` is a 4-item vector that describes the levels of the state indicator that [`⎕SI`](si.md) lists, the most recent first:

|Item|Content|
|---|---|
|`1⊃R`|A Boolean vector with one item for each level: `1` if the level localises `Y`|
|`2⊃R`|An integer vector with one item for each level: the state of the function or operator named `Y` when the level started:<br>`0` – not in the state indicator<br>`1` – suspended<br>`2` – pendent, whether or not it is also suspended|
|`3⊃R`|An integer vector with one item for each level that localises `Y`: the name class of `Y` when the level started, as [`⎕NC`](nc.md) gives it, which is `¯1` for a system variable|
|`4⊃R`|A vector with one item for each non-zero item of `3⊃R`: the value of `Y` when the level started, as an [`⎕OR`](or.md) for a function or operator|

A level localises `Y` if `Y` is in the header of a traditional function or operator, if the function localises it with [`⎕SHADOW`](shadow.md), or if a dfn assigns it.

In the example, `A` was a variable (name class `2`) when `Inner` and `Middle` started, and undefined when `Outer` started. `4⊃R` contains the values that the localisations in `Inner` and `Middle` hide.

<h3 class="example">Examples</h3>

`Top` is pendent when `Leaf` starts:

```apl
      ∇ R←Top
        R←Leaf
      ∇
      ∇ R←Leaf
        R←⎕STATE 'Top'
      ∇
      Top
 0 0  2 0
```

Both functions localise the system variable `⎕IO`:

```apl
      ∇ Outer2;⎕IO
        ⎕IO←0
        Inner2
      ∇
      ∇ Inner2;⎕IO
        ⎕IO←1
        ⎕←⎕STATE '⎕IO'
      ∇
      Outer2
 1 1  0 0  ¯1 ¯1  0 1
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕STATE STATE
</div>
