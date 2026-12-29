---
search:
  boost: 2
---

# <span>Save Workspace</span> `{R}←{X}⎕SAVE Y`{{key}}

This function saves the active workspace to a file.

<h2 class="example">Example</h2>

```apl
      sales←120 340 560
      ⎕SAVE 'accounts'
      ⎕NEXISTS 'accounts.dws'
1
```

## Right Argument

`Y` is a character vector or scalar that contains the name of the workspace file, relative to the current working directory unless it is a full path. If the name has no extension, `⎕SAVE` adds the first extension that the configuration parameter [**WSEXT**](../../windows-installation-and-configuration-guide/configuration-parameters/wsext.md) gives, which is `.dws` by default. A name has an extension if the part after the last directory separator contains a period. [Workspaces](../../programming-reference-guide/introduction/workspaces.md) describes the rules for workspace names.

`⎕SAVE` replaces an existing workspace file of the same name without warning. It signals `DOMAIN ERROR` if the file cannot be created, for example because the directory does not exist, or if a file of that name exists and is not a workspace or session file.

Unlike [`)SAVE`](../system-commands/save.md), `⎕SAVE` does not change [`⎕WSID`](wsid.md).

## Left Argument

`X` determines whether the workspace is saved with its state indicator:

|`X`|Effect|
|---|---|
|`1`<br><small>(default)</small>|The workspace is saved with its state indicator. When [`⎕LOAD`](load.md) loads it, execution resumes where `⎕SAVE` returned, and [`⎕LX`](lx.md) does not run. When [`)LOAD`](../system-commands/load.md) loads it, or the interpreter loads it at start-up, the functions in the state indicator are suspended, and `⎕LX` runs.|
|`0`|The workspace is saved without a state indicator, as if after [`)RESET`](../system-commands/reset.md). When it is loaded, `⎕LX` runs.|

With a left argument of `1`, `⎕SAVE` signals `DOMAIN ERROR` if any thread other than thread 0 is running, or if any Editor or Debugger windows are open.

## Result

`R` is a [shy](../../programming-reference-guide/introduction/results.md#shy-results) Boolean scalar: `1` when `⎕SAVE` saves the workspace, and `0` when execution resumes after `⎕LOAD` loads it.

<h3 class="example">Example</h3>

```apl
      ⎕←(1+⎕SAVE 'snapshot')⊃'Resumed' 'Saved'
Saved
      ⎕LOAD 'snapshot'
Resumed
```

## Saved Contents

The workspace file includes the values of all system variables except [`⎕PATH`](path.md) and [`⎕PW`](pw.md), which relate to the session, and all GUI objects. [`2400⌶`](../primitive-operators/i-beam/set-workspace-save-options.md) makes saving clear all trace, stop, and monitor settings.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕SAVE SAVE
</div>
