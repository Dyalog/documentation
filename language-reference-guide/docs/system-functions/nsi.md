---
search:
  boost: 2
---

# <span>State Indicator Namespace Names</span> `R←⎕NSI`{{key}}

This is a system constant: the names of the namespaces from which the defined functions and operators in the [state indicator](../system-commands/si.md) were called.

<h2 class="example">Example</h2>

```apl
      )NS utils
#.utils
      )CS utils
#.utils
      ∇ R←Callers
        R←⎕SI,⍪⎕NSI
      ∇
      )CS
#
      )NS app
#.app
      )CS app
#.app
      ∇ R←Run
        R←#.utils.Callers
      ∇
      )CS
#
      app.Run
 Callers  #.app
 Run      #
```

## Result

`R` is a vector of character vectors with one item for each item of [`⎕SI`](si.md), the most recent first. Each item is the default display form of the namespace that was current where the function or operator was called: in the calling function, after any change of space with [`⎕CS`](cs.md), or in the Session. This is not necessarily the namespace where the function is defined, which [`⎕XSI`](xsi.md) shows, or where it is running.

The default display form is what [_format_ (`⍕`)](../primitive-functions/format.md) gives for the namespace if no display form is set with [`⎕DF`](df.md): its full path name or, for an unnamed namespace, a form such as `#.[Namespace]`, which cannot be used to refer to the namespace. [`⎕RSI`](rsi.md) gives references to the same namespaces.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NSI NSI
</div>
