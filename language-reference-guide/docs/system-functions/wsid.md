---
search:
  boost: 2
---

# <span>Workspace Identification</span> `⎕WSID`

This is a system variable: the name of the active workspace.

<h2 class="example">Example</h2>

```apl
      ⎕WSID
CLEAR WS
      ⎕WSID←'accounts'
      )SAVE
accounts.dws ⍝ saved Tue Dec 29 10:49:29 2026
```

## Value

`⎕WSID` is a character vector or scalar. [`)SAVE`](../system-commands/save.md) without a name saves the workspace under this name, relative to the current working directory unless it is a full path. If the name has no extension, `)SAVE` adds the first extension that the configuration parameter [**WSEXT**](../../windows-installation-and-configuration-guide/configuration-parameters/wsext.md) gives, which is `.dws` by default. [Workspaces](../../programming-reference-guide/introduction/workspaces.md) describes the rules for workspace names.

In a clear workspace, `⎕WSID` is `'CLEAR WS'`, and `)SAVE` without a name does not save the workspace. [`)LOAD`](../system-commands/load.md) and [`⎕LOAD`](load.md) set `⎕WSID` to the name of the loaded workspace, and `)SAVE` with a name sets it to that name. [`⎕SAVE`](save.md) does not change it.

When `)LOAD`, `⎕LOAD`, or `)SAVE` sets the name, `⎕WSID` omits an extension that **WSEXT** lists (ignoring case on Microsoft Windows), but `)SAVE` without a name still uses the full file name. Assigning to `⎕WSID` replaces the full file name, and keeps any extension in the assigned name. For example, after `⎕LOAD 'accounts.DWS'`, `⎕WSID` has no extension and `)SAVE` writes `accounts.DWS`, but after `⎕WSID←⎕WSID`, `)SAVE` writes `accounts.dws`.

## Scope

`⎕WSID` has [workspace scope](system-functions-by-category.md#system-variables). Every namespace sees the same value.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕WSID WSID
</div>
