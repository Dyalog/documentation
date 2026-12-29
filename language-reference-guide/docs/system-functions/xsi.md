---
search:
  boost: 2
---

# <span>Extended State Indicator</span> `R←⎕XSI`{{key}}

This is a system constant: the full path names of the defined functions and operators in the [state indicator](../system-commands/si.md).

<h2 class="example">Example</h2>

```apl
      )NS app
#.app
      )CS app
#.app
      ∇ Start
        ⎕CS #
        Mean 3 1 5
      ∇
      )CS
#
      ∇ R←Mean X
        R←(+/X)÷count
      ∇
      app.Start
VALUE ERROR: Undefined name: count
Mean[1] R←(+/X)÷count
                ∧
      )SI
#.Mean[1]*
[#] #.app.Start[2]
      ⎕XSI
 #.Mean  #.app.Start
```

## Result

`R` is a vector of character vectors with one item for each item of [`⎕SI`](si.md), the most recent first. Each item is the full path name of the function or operator in the namespace where it is defined, even if it has changed space with [`⎕CS`](cs.md). In the example, `Start` is running in `#`, but its full path name is `#.app.Start`. The item for an unnamed dfn is empty.

A name in `R` refers to its function only if the function is in a named namespace. For a function in an unnamed namespace, the path is the default display form of the namespace, such as `#.[Namespace]`, even if a name such as `app.sub` refers to the namespace. [`⎕RSI`](rsi.md) gives references, instead of names, to the namespaces from which the functions were called.

<h3 class="example">Example</h3>

```apl
      )RESET
      ns←⎕NS ⍬
      ⎕CS ns
      ∇ R←Where
        R←⎕XSI
      ∇
      ⎕CS #
      ns.Where
 #.[Namespace].Where
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕XSI XSI
</div>
