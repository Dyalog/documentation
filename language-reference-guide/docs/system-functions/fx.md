---
search:
  boost: 2
---

# <span>Define Functions</span> `{R}←⎕FX Y`{{key}}

This function defines a function or operator from its representation.

<h2 class="example">Example</h2>

```apl
      ⎕FX 'R←Mean X' 'R←(+/X)÷≢X'
      Mean 1 2 3 4
2.5
```

## Right Argument

`Y` is the representation of a function or operator, in one of these forms:

- a character matrix with one line in each row, such as the result of [`⎕CR`](cr.md)
- a vector with one line in each item, such as the result of [`⎕NR`](nr.md), where each item is a character vector or scalar
- a character vector such as the result of [`⎕VR`](vr.md), where the first line starts with `∇`, each other line starts with its line number in brackets, the last line is `∇`, and the lines are separated by carriage returns (`⎕UCS 13`)
- the result of [`⎕OR`](or.md)

Blanks are allowed anywhere except within names and constants. In a matrix or vector, as in `⎕VR` form, the first line can start with `∇` and the last line can be `∇`. If the first line starts with `∇`, the last line must be `∇`.

A character vector without carriage returns is a vector of lines that each have one character. A definition with one line, such as the dfn `Double←{2×⍵}` or the traditional function `(x y)←x Pair y`, must therefore be a vector with one item, such as `,⊂'(x y)←x Pair y'`, or a matrix with one row, such as `⍉⍪'(x y)←x Pair y'`. An enclosed character vector is a scalar, which signals `RANK ERROR`.

## Result

If `⎕FX` defines the function or operator, the [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is its name, as a character vector.

Otherwise, `R` is not shy, and is the index of the first line of `Y` that prevents the definition. `⎕IO` is an implicit argument of `⎕FX`. The definition fails if:

- the header is not valid, for example, because it has too many names, or its name or a local name is not a valid name (`R` is the index of the header)
- the name is that of a variable, a namespace, or a visible label (`R` is the index of the header)
- a line is not a character vector or scalar (`R` is the index of that line)
- the first line starts with `∇`, but the last line is not `∇` (`R` is the index of the last line)
- a dfn or dop has an unmatched brace, parenthesis, or bracket (`R` is the index of the first line), because [array notation](../../programming-reference-guide/introduction/arrays/array-notation.md#defined-functions) lets a parenthesis or bracket span several lines
- a declarative statement, such as `:Implements Trigger` with no names, is not valid (`R` is the index of that line)

`⎕FX` does not check the statements of a traditional function. A statement with a syntax error, such as an unmatched parenthesis, or a control structure that is not closed, signals an error only when it runs.

<h3 class="example">Example</h3>

The header of the first definition has too many names, and the third line of the second is not a character vector:

```apl
      ⎕FX 'R←Mean X Y Z' 'R←(+/X)÷≢X'
1
      ⎕FX 'R←Mean X' 'R←(+/X)÷≢X' 42
3
      ⎕IO←0
      ⎕FX 'R←Mean X' 'R←(+/X)÷≢X' 42
2
```

## Normalised Source

`⎕FX` defines the function or operator in normalised form, and does not keep its source as typed: redundant blanks outside comments are removed, system names are written in upper case, and numbers are written in their simplest form. [`⎕ATX`](atx.md) returns the normalised source. [`⎕FIX`](fix.md) keeps the source as typed.

<h3 class="example">Example</h3>

```apl
      ⍪62 ⎕ATX ⎕FX 'r ← Foo' '  r←   ⎕dr 1.000'
  r←Foo
  r←⎕DR 1
      2 ⎕FIX 'r ← Goo' '  r←   ⎕dr 1.000'
      ⍪62 ⎕ATX 'Goo'
 r ← Goo
   r←   ⎕dr 1.000
```

## Namespaces

`⎕FX` defines the function or operator in the current namespace. To define it in another namespace, prefix `⎕FX` with the name of the namespace, or a reference to it.

<h3 class="example">Example</h3>

```apl
      Stats←⎕NS ⍬
      Stats.⎕FX 'R←Mean X' 'R←(+/X)÷≢X'
      Stats.Mean 1 2 3 4
2.5
```

In a scripted namespace, class, or instance, `⎕FX` defines the function or operator, but does not add it to the script, which `⎕ATX` returns unchanged. The Editor and `⎕FIX` update a script.

## Replacing a Definition

`⎕FX` replaces an existing definition immediately, including that of a [locked](lock.md) function or operator: `⎕ATX` reports the new definition, and every subsequent call uses it, as does a suspended instance when execution resumes. An instance that is _pendent_, that is, in the state indicator without a suspension mark (`*`), continues to run the definition it started with until it completes or is cleared from the state indicator.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FX FX
</div>
