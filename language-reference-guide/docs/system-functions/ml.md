---
search:
  boost: 2
---

# <span>Migration Level</span> `⎕ML`

`⎕ML` determines how closely some primitive functions follow IBM's APL2.

`⎕ML` is an [implicit argument](../primitive-functions/notes.md#implicit-arguments) of:

- monadic functions: [`∊`](../primitive-functions/enlist.md), [`↑`](../primitive-functions/mix.md), [`⊃`](../primitive-functions/first.md), [`≡`](../primitive-functions/depth.md)
- dyadic functions: [`⊂`](../primitive-functions/partitioned-enclose.md)
- system functions: [`⎕TC`](tc.md)

<h2 class="example">Example</h2>

```apl
      X←2(3 4)
      ⊃X
2
      ⎕ML←2
      ⊃X
2 0
3 4
```

## Value

`⎕ML` is one of:

- `0` – monadic `∊` is [_type_](../primitive-functions/type.md), monadic `↑` is [_mix_](../primitive-functions/mix.md), monadic `⊃` is [_first_](../primitive-functions/first.md), monadic `≡` ([_depth_](../primitive-functions/depth.md)) is negative for an array of uneven depth, dyadic `⊂` is [_partitioned enclose_](../primitive-functions/partitioned-enclose.md), and the items of [`⎕TC`](tc.md) are backspace, line feed, and carriage return, in that order.
- `1` – as `0`, but monadic `∊` is [_enlist_](../primitive-functions/enlist.md) (default).
- `2` – as `1`, but monadic `↑` is _first_, monadic `⊃` is _mix_, and monadic `≡` is positive for an array of uneven depth.
- `3` – as `2`, but dyadic `⊂` is [_partition_](../primitive-functions/partition.md), like `⊆`, and the items of `⎕TC` are backspace, carriage return, and line feed, in that order.

A value that does not have exactly one element signals `LENGTH ERROR`, and any other value signals `DOMAIN ERROR`. The configuration parameter [**DEFAULT_ML**](../../windows-installation-and-configuration-guide/configuration-parameters/default-ml.md) sets the value in a clear workspace.

<h3 class="example">Example</h3>

```apl
      X←2(3 4)
      ⎕ML←0
      ∊X
0  0 0
      ⎕ML←1
      ∊X
2 3 4
      ⎕ML←2
      ↑X
2
      ≡X
2
      ⎕ML←3
      1 1 0 1⊂1 2 3 4
 1 2  4 
      ⎕UCS ⎕TC
8 13 10
```

!!! Hint "Hints and Recommendations"
    With the default value, `⊃0⍴⊂` gives the type of an array, as monadic `∊` does when `⎕ML` is `0`, and `|≡` gives the depth as a positive number, as `≡` does when `⎕ML≥2`:

    ```apl
          ⎕ML←1
          X←2(3 4)
          ⊃0⍴⊂X
    0  0 0
          |≡X
    2
    ```

## Scope

`⎕ML` has [namespace scope](system-functions-by-category.md#system-variables). A new namespace starts with the value of the namespace that creates it, and a function that localises `⎕ML` starts with its current value. In a dfn, an assignment to `⎕ML` is [local to the dfn](../../programming-reference-guide/defined-functions-and-operators/dfns-and-dops/global-local-names.md), as for any other name.

<h3 class="example">Example</h3>

```apl
      ⎕ML←1
      {⎕ML←2 ⋄ ↑⍵}2(3 4)
2
      ↑2(3 4)
2 0
3 4
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕ML ML
</div>
