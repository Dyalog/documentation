---
search:
  boost: 2
---

# <span>State Indicator</span> `R←⎕SI`{{key}}

This is a system constant: the names of the defined functions and operators in the [state indicator](../system-commands/si.md).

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
      ⎕SI
 Mean  Run  Main
```

## Result

`R` is a vector of character vectors with one item for each defined function or operator in the state indicator, the most recent first. Each item is a name without its namespace path; [`⎕XSI`](xsi.md) gives the full path names. The item for an unnamed dfn is empty.

Other levels of the state indicator, such as the `⍎` in the example, have no item in `R`, but [`⎕STACK`](stack.md) includes them. [`⎕LC`](lc.md), `⎕XSI`, [`⎕NSI`](nsi.md), and [`⎕RSI`](rsi.md) have one item for each item of `R`.

In a thread, `R` also includes the functions of the thread that started it.

<h3 class="example">Example</h3>

A function can find the name of the function that called it:

```apl
      ∇ Log msg
        ⎕←(2⊃⎕SI),': ',msg
      ∇
      ∇ Save
        Log 'saving'
      ∇
      Save
Save: saving
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕SI SI
</div>
