---
search:
  boost: 2
---

# <span>Load Workspace</span> `⎕LOAD Y`{{key}}

This function replaces the active workspace with a saved workspace.

<h2 class="example">Example</h2>

```apl
      sales←120 340 560
      )SAVE accounts
accounts.dws ⍝ saved Tue Dec 29 10:49:29 2026
      )CLEAR
clear ws
      ⎕LOAD 'accounts'
      sales
120 340 560
```

## Right Argument

`Y` is a character vector or scalar that contains the name of a workspace file. If the name has no directory, the configuration parameter [**WSPATH**](../../windows-installation-and-configuration-guide/configuration-parameters/wspath.md) gives the directories to search, and a relative directory is relative to the current working directory. If the name has no extension, [**WSEXT**](../../windows-installation-and-configuration-guide/configuration-parameters/wsext.md) gives the extensions to try.

If the file cannot be found or read, or is not a workspace, `⎕LOAD` signals `DOMAIN ERROR`.

## Loading

The saved workspace replaces the active workspace, including its state indicator, and nothing after `⎕LOAD` runs. It sets [`⎕WSID`](wsid.md) to the name of the workspace.

What happens next depends on how the workspace was saved:

- If [`⎕SAVE`](save.md) saved it with a left argument of `1` (the default), execution resumes where `⎕SAVE` returned, with the result `0`, in the namespace where `⎕SAVE` ran. The state indicator is as it was when the workspace was saved.
- Otherwise, the root namespace `#` is the current namespace, and the expression in [`⎕LX`](lx.md) runs there.

If the interpreter was started with the [`-x` option](../../windows-installation-and-configuration-guide/apl-command-line.md#command-line), `⎕LX` does not run.

!!! windows "Dyalog on Microsoft Windows"
    GUI objects in the workspace whose [Visible](../../object-reference/properties/visible.md) property is `1` are displayed. If the workspace has a non-empty [`⎕SM`](sm.md) but no [SM](../../object-reference/objects/sm.md) object, the form that `⎕SM` defines is displayed in a window.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕LOAD LOAD
</div>
