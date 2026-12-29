---
search:
  boost: 2
---

# <span>Line Counter</span> `R←⎕LC`{{key}}

This is a system constant: the line numbers at which the defined functions and operators in the [state indicator](../system-commands/si.md) are suspended or pendent.

<h2 class="example">Example</h2>

```apl
      ∇ Main
        ⍝ Run a calculation that the user chooses
        Run 'Mean 3 1 5'
      ∇
      ∇ Run expr
        ⍝ Run expr and display its result
        ⎕←⍎expr
      ∇
      ∇ R←Mean X
        R←(+/X)÷count
      ∇
      Main
VALUE ERROR: Undefined name: count
Mean[1] R←(+/X)÷count
                ∧
      )SI
#.Mean[1]*
⍎
#.Run[2]
#.Main[2]
      ⎕LC
1 2 2
```

## Result

`R` is an integer vector with one item for each defined function or operator in the state indicator, the most recent first. Its items correspond to those of [`⎕SI`](si.md), [`⎕XSI`](xsi.md), [`⎕NSI`](nsi.md), and [`⎕RSI`](rsi.md). Each item is the number of the line that the function or operator is running, or on which it is suspended or pendent. In a dfn or dop, the line with the opening brace is line 0, and a dfn defined on one line is therefore always on line 0. When a [stop control](stop.md) on line 0 halts a function, its line is 0.

[`50100⌶`](../primitive-operators/i-beam/line-count.md) gives only the first items of `R`, which is more efficient when only the most recent lines are needed.

## Resuming Execution

Branching to `⎕LC` resumes the suspended function at the line on which it is suspended:

```apl
      count←3
      →⎕LC
3
      ⍴⎕LC
0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕LC LC
</div>
