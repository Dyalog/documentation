---
search:
  boost: 2
---

# <span>Index Origin</span> `⎕IO`

`⎕IO` is the index of the first position along each axis of an array.

`⎕IO` is an [implicit argument](../primitive-functions/notes.md#implicit-arguments) of:

- monadic functions: [`⍳`](../primitive-functions/index-generator.md), [`?`](../primitive-functions/roll.md), [`⍒`](../primitive-functions/grade-down.md), [`⍋`](../primitive-functions/grade-up.md), [`⍸`](../primitive-functions/where.md)
- dyadic functions: [`⍳`](../primitive-functions/index-of.md), [`?`](../primitive-functions/deal.md), [`⍒`](../primitive-functions/dyadic-grade-down.md), [`⍋`](../primitive-functions/dyadic-grade-up.md), [`⍉`](../primitive-functions/dyadic-transpose.md), [`⊃`](../primitive-functions/pick.md), [`⌷`](../primitive-functions/index-function/index.md), [`⍸`](../primitive-functions/interval-index.md)
- operators: [`⌸`](../primitive-operators/key.md), [`@`](../primitive-operators/at.md)
- system functions: [`⎕FX`](fx.md), [`⎕JSON`](json.md) (in error messages)
- other syntax: bracket indexing and bracket axis, indexed assignment

<h2 class="example">Example</h2>

```apl
      ⍳5
1 2 3 4 5
      ⎕IO←0
      ⍳5
0 1 2 3 4
```

## Axes

`⎕IO` is also the number of the first axis of an array. This applies to bracket axis and to the left argument of dyadic _transpose_ ([`⍉`](../primitive-functions/dyadic-transpose.md)).

<h3 class="example">Example</h3>

```apl
      ⎕IO←0
      +/[0]2 3⍴⍳6
3 5 7
      'ABC',[¯0.5]'='
ABC
===
      1 0⍉2 3⍴⍳6
0 3
1 4
2 5
```

## Value

`⎕IO` is one of:

- `0` – the first index is `0`.
- `1` – the first index is `1` (default).

A value that does not have exactly one element signals `LENGTH ERROR`, and any other value signals `DOMAIN ERROR`. The configuration parameter [**DEFAULT_IO**](../../windows-installation-and-configuration-guide/configuration-parameters/default-io.md) sets the value in a clear workspace.

## Scope

`⎕IO` has [namespace scope](system-functions-by-category.md#system-variables). A new namespace starts with the value of the namespace that creates it, and a function that localises `⎕IO` starts with its current value. In a dfn, an assignment to `⎕IO` is [local to the dfn](../../programming-reference-guide/defined-functions-and-operators/dfns-and-dops/global-local-names.md), as for any other name.

<h3 class="example">Example</h3>

```apl
      ⎕IO←1
      {⎕IO←0 ⋄ ⍳⍵}3
0 1 2
      ⍳3
1 2 3
```

!!! Hint "Hints and Recommendations"
    A primitive function can use a different index origin, without an assignment to `⎕IO`, by calling it in a temporary namespace that has the other value. [Array notation](../../programming-reference-guide/introduction/arrays/array-notation.md#namespaces) creates such a namespace:

    ```apl
          (⎕IO:0).⍳5
    0 1 2 3 4
          ⎕IO
    1
    ```

    Do this with `?` only if `⎕RL` selects the operating system's random number generator, that is, if `2=⊃⌽⎕RL`. With the other generators, the temporary namespace advances its own copy of the generator, and the calls can give the same numbers, even when the seed is `⍬`:

    ```apl
          ⎕RL←⍬ 1
          ((⎕IO:0).?5⍴1000)≡(⎕IO:0).?5⍴1000
    1
    ```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕IO IO
</div>
