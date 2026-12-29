---
search:
  boost: 2
---

# <span>Execution Stack</span> `R←⎕STACK`{{key}}

This is a system constant: a matrix that describes each level of the execution stack, including the definitions of the defined functions and operators in the [state indicator](../system-commands/si.md).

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
      ⎕STACK
       *
 ∇Mean
       ⍎
 ∇Run
 ∇Main
       *
```

## Result

`R` is a two-column matrix with one row for each level, the most recent first. `R[;1]` contains the [`⎕OR`](or.md) of each defined function or operator, and `' '` for every other level. `R[;2]` identifies the kind of level:

|`R[;2]`|Level|
|---|---|
|`' '`|A defined function or operator|
|`'*'`|The Session|
|`'⍎'`|_Execute_ ([`⍎`](../primitive-functions/execute.md)) or [`85⌶`](../primitive-operators/i-beam/execute-expression.md)|
|`'⎕'`|[Evaluated input](evaluated-input-output.md)|
|`'⎕DQ'`|A callback function that [`⎕DQ`](dq.md) runs|
|`'&'`|The start of the current thread; the rows after it are those of the thread that started it|
|The operator's symbol, such as `'¨'`|Some primitive operators, when they apply a defined function|

## Pendent Functions

When a pendent function is redefined, the new definition applies to later calls, and the pendent call continues with the definition that it started with. `⎕STACK` contains the definition that is running. Continuing the example at the start of this page, in which `Run` is pendent:

```apl
      ∇ Run expr
        ⍝ Run expr and display it with its result
        ⎕←expr,' = ',⍕⍎expr
      ∇
      ⊃⎕STACK[4;1]
     ∇ Run expr
[1]   ⍝ Run expr and display its result
[2]    ⎕←⍎expr
     ∇
      count←3
      →⎕LC
3
      Main
Mean 3 1 5 = 3
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕STACK STACK
</div>
