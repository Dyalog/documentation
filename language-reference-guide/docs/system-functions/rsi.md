---
search:
  boost: 2
---

# <span>State Indicator Namespace References</span> `R←⎕RSI`{{key}}

This is a system constant: references to the namespaces from which the defined functions and operators in the [state indicator](../system-commands/si.md) were called.

<h2 class="example">Example</h2>

A function in a utility namespace can use the namespace that called it:

```apl
      )NS utils
#.utils
      )CS utils
#.utils
      ∇ R←Get name
        R←(⊃⎕RSI)⍎name
      ∇
      )CS
#
      x←42
      utils.Get 'x'
42
      )NS app
#.app
      app.x←'hello'
      )CS app
#.app
      #.utils.Get 'x'
hello
```

## Result

`R` is a vector of references with one item for each item of [`⎕SI`](si.md), the most recent first. Each item refers to the namespace that was current where the function or operator was called: in the calling function, after any change of space with [`⎕CS`](cs.md), or in the Session. This is not necessarily the namespace where the function is defined, which [`⎕XSI`](xsi.md) shows, or where it is running.

[`⎕NSI`](nsi.md) gives the default display forms of the same namespaces, which are their full path names, except for unnamed namespaces.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕RSI RSI
</div>
