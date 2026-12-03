---
search:
  boost: 2
---

# <span>Digits</span> `R←⎕D`{{key}}

This is a system constant, a simple character vector of the ten digits from `0` to `9`, in ascending order. With _index of_ ([`⍳`](../primitive-functions/index-of.md)), it converts digits to their numeric values.

<h2 class="example">Examples</h2>

```apl
      ⎕D
0123456789
      ¯1+⎕D⍳'2026'
2 0 2 6
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕D
</div>
