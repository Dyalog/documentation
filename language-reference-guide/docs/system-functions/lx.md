---
search:
  boost: 2
---

# <span>Latent Expression</span> `⎕LX`

`⎕LX` is an expression that runs when the workspace is loaded.

<h2 class="example">Example</h2>

```apl
      ⎕LX←'⎕←''Welcome'''
      )SAVE greeting
greeting.dws ⍝ saved Tue Dec 29 10:49:29 2026
      )LOAD greeting
./greeting.dws ⍝ saved Tue Dec 29 10:49:29 2026
Welcome
```

## Running the Expression

[`)LOAD`](../system-commands/load.md) and [`⎕LOAD`](load.md) run `⎕LX` after they load the workspace, in the root namespace `#`, and so does the interpreter when it loads a workspace at start-up. An error in the expression is reported in the Session.

`⎕LX` does not run when `⎕LOAD` loads a workspace that [`⎕SAVE`](save.md) saved with a left argument of `1`, because execution resumes where `⎕SAVE` returned instead.

The interpreter does not run `⎕LX` at start-up if it is started with the [`-x` option](../../windows-installation-and-configuration-guide/apl-command-line.md#command-line), or if the configuration parameter [**LX**](../../windows-installation-and-configuration-guide/configuration-parameters/lx.md) gives an expression to run instead.

!!! unix "Dyalog on Unix"
    The `-x` option also stops `⎕LX` from running when a workspace is loaded later in the session.

## Value

`⎕LX` is a character vector or scalar. Assigning a number signals `DOMAIN ERROR`, and assigning a matrix signals `RANK ERROR`. In a clear workspace, `⎕LX` is `''`.

## Scope

`⎕LX` has [workspace scope](system-functions-by-category.md#system-variables). Every namespace sees the same value.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕LX LX
</div>
