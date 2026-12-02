---
search:
  exclude: true
---

# <span>Copy from Workspace</span> `⎕CY`

`⎕CY` copies objects from a saved workspace into the active workspace.

## Copy Definitions from Workspace

[Monadic `⎕CY`](cy-monadic.md) copies all the definitions in a workspace, here the workspace `util`, which is supplied with Dyalog:

```apl
      ⎕CY'util'
      ⍴⎕NL ⍳9
47 11
```

## Copy Objects from Workspace

[Dyadic `⎕CY`](cy-dyadic.md) copies the objects that its left argument names:

```apl
      'DISPLAY'⎕CY'util'
      ⎕NL ⍳9
DISPLAY
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕CY CY
</div>
