---
search:
  boost: 2
---

# <span>Copy Definitions from Workspace</span> `{R}←⎕CY Y`{{key}}

This function copies all the definitions in a saved workspace into the active workspace. [Dyadic `⎕CY`](cy-dyadic.md) copies only the objects that it names.

<h2 class="example">Example</h2>

The workspace `util`, which is supplied with Dyalog, defines the function `DISPLAY`:

```apl
      ⎕CY'util'
      DISPLAY 1 2 3
┌→────┐
│1 2 3│
└~────┘
```

## Right Argument

`Y` is the name of a saved workspace, as a character scalar or vector, following the [rules for workspace names](../../programming-reference-guide/introduction/workspaces.md). If the name has no extension, the extension given by the [**WSEXT**](../../windows-installation-and-configuration-guide/configuration-parameters/wsext.md) configuration parameter is implied. If the name has no directory, the [**WSPATH**](../../windows-installation-and-configuration-guide/configuration-parameters/wspath.md) configuration parameter determines where the workspace is searched for.

If `Y` does not identify a workspace that can be read, `⎕CY` signals `DOMAIN ERROR`. If `Y` identifies a session file, nothing is copied.

## Result

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is an empty vector, `0⍴⊂''`.

## Copied Definitions

`⎕CY` copies every function, operator, variable, namespace, class, and instance in the workspace, but not its system variables.

If a function is suspended in the saved workspace, a name that the function localises is copied with its local value, and a label of the function is copied as a variable whose value is the label's line number.

<h3 class="example">Example</h3>

[`⎕ML`](ml.md) is `0` in `util`, but `⎕CY` leaves it unchanged:

```apl
      ⎕CY'util'
      ⎕ML
1
```

## Destination

`⎕CY` copies the definitions into the namespace in which it runs. Each copied object replaces any object of the same name there, whatever its kind. If a function on the stack localises a name, the copy is assigned to the local name, and the global object of that name is unchanged.

If a name to be copied is a label of a suspended function, `⎕CY` signals `DOMAIN ERROR`. Other objects might already have been copied by then.

<h3 class="example">Example</h3>

```apl
      a←()
      a.⎕CY'util'
      a.DISPLAY 1 2 3
┌→────┐
│1 2 3│
└~────┘
      ⎕NL ⍳9
a
```

### Functions on the Stack

If a copied function replaces a function that is running or suspended, the name refers to the copied function, while the replaced function stays on the stack until it completes.

<h4 class="example">Example</h4>

The suspended `DISPLAY` runs to completion after `DISPLAY` has been copied from `util`:

```apl
      ∇ R←DISPLAY X
        R←Y
      ∇
      DISPLAY 1
VALUE ERROR: Undefined name: Y
DISPLAY[1] R←Y
             ∧
      ⎕CY'util'
      DISPLAY 1 2 3
┌→────┐
│1 2 3│
└~────┘
      )SI
#.DISPLAY[1]*
      Y←5
      →⎕LC
5
```

## Classes

If the active workspace contains a class that uses a copied class as its base class, or includes a copied namespace with `:Include`, the class keeps using the original definition until it is fixed again. [Dyadic `⎕CY`](cy-dyadic.md#referenced-classes) shows an example.

## Restrictions

A GUI object can be copied only into a namespace that is a suitable parent for it. For example, a Group object can be copied only into a Form, SubForm, or Group.

When copying between the Classic and Unicode editions, `⎕CY` signals `TRANSLATION ERROR` if any object in the workspace fails the conversion between Unicode and [`⎕AV`](av.md) indices described under [Character Representation](avu.md#character-representation).

If the active workspace becomes full during copying, `⎕CY` signals `WS FULL`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕CY CY
</div>
