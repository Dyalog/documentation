---
search:
  boost: 2
---

# <span>Workspace Identification</span> `⎕WSID`

`⎕WSID` is the name of the active workspace.

<h2 class="example">Example</h2>

```apl
      ⎕WSID
CLEAR WS
      ⎕WSID←'accounts'
      )SAVE
accounts.dws ⍝ saved Tue Dec 29 10:49:29 2026
```

## Value

`⎕WSID` is a character vector or scalar. [`)SAVE`](../system-commands/save.md) without a name saves the workspace under this name, relative to the current working directory unless it is a full path, and adds a file extension if the name has none. [Workspaces](../../programming-reference-guide/introduction/workspaces.md) describes the rules for workspace names.

In a clear workspace, `⎕WSID` is `'CLEAR WS'`, and `)SAVE` without a name does not save the workspace. [`)LOAD`](../system-commands/load.md) and [`⎕LOAD`](load.md) set `⎕WSID` to the name of the loaded workspace without its extension, and `)SAVE` with a name sets it to that name. [`⎕SAVE`](save.md) does not change it.

Assigning a number signals `DOMAIN ERROR`, and assigning a matrix signals `RANK ERROR`.

## Scope

`⎕WSID` has [workspace scope](system-functions-by-category.md#system-variables). Every namespace sees the same value.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕WSID WSID
</div>
