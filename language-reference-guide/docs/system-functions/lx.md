---
search:
  boost: 2
---

# <span>Latent Expression</span> `⎕LX`

This is a system variable: an expression that runs when the workspace is loaded.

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

If the interpreter was started with the [`-x` option](../../windows-installation-and-configuration-guide/apl-command-line.md#command-line), `⎕LX` does not run, either at start-up or when a workspace is loaded later in the session.

At start-up, `⎕LX` does not run if the configuration parameter [**LX**](../../windows-installation-and-configuration-guide/configuration-parameters/lx.md) is set, even to an empty value. The parameter gives an expression to run instead, and does not change the value of `⎕LX`. Run-time applications and the Classic edition ignore the parameter.

## Value

`⎕LX` is a character vector or scalar. In a clear workspace, `⎕LX` is `''`.

!!! Hint "Hints and Recommendations"
    To set `⎕LX` to an expression that contains quotes without doubling them, assign it from [`⍞`](character-input-output.md) and type the expression:
    ```apl
          ⎕LX←⍞
    ⎕←'Welcome'
          ⎕LX
    ⎕←'Welcome'
    ```

## Scope

`⎕LX` has [workspace scope](system-functions-by-category.md#system-variables). Every namespace sees the same value.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕LX LX
</div>
