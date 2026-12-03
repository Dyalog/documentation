---
search:
  boost: 2
---

# <span>Copy Objects from Workspace</span> `{R}←X ⎕CY Y`{{key}}

This function copies named objects from a saved workspace or session file into the active workspace. [Monadic `⎕CY`](cy-monadic.md) copies all the definitions in a workspace.

<h2 class="example">Example</h2>

The workspace `util`, which is supplied with Dyalog, defines the function `DISPLAY`:

```apl
      'DISPLAY'⎕CY'util'
      DISPLAY 'abc'
┌→──┐
│abc│
└───┘
```

## Left Argument

`X` is the names of the objects to copy, as a character scalar or vector containing one name, a character matrix with one name in each row, or a vector of character vectors with one name in each item. Each name is one of:

- the name of an object in the workspace
- the name of a system variable, such as `'⎕ML'`
- the path to an object in a namespace, such as `'ns.v'` or `'#.ns.v'`, in which case the object is copied under its own name, `v`

If any name does not identify an object in the workspace, `⎕CY` signals `DOMAIN ERROR` and copies nothing.

<h3 class="example">Example</h3>

[`⎕ML`](ml.md) is `0` in `util`, and `contents` is a variable in its namespace `notes`:

```apl
      '⎕ML'⎕CY'util'
      ⎕ML
0
      'LJUST' 'RJUST'⎕CY'util'
      'notes.contents'⎕CY'util'
      ⎕NL ⍳9
LJUST   
RJUST   
contents
```

## Right Argument

`Y` is the name of a saved workspace or session file, as a character scalar or vector, following the [rules for workspace names](../../programming-reference-guide/introduction/workspaces.md). If the name has no extension, the extension given by the [**WSEXT**](../../windows-installation-and-configuration-guide/configuration-parameters/wsext.md) configuration parameter is implied. If the name has no directory, the [**WSPATH**](../../windows-installation-and-configuration-guide/configuration-parameters/wspath.md) configuration parameter determines where the workspace is searched for.

If `Y` does not identify a workspace or session file that can be read, `⎕CY` signals `DOMAIN ERROR`.

### Session Files

If `Y` identifies a session file, each name in `X` is a path in [`⎕SE`](se.md), such as `'⎕SE.Dyalog'`. Each of these can be copied from the saved `⎕SE`:

- a function or variable in any namespace, whatever the current namespace
- a namespace that contains no GUI objects, whatever the current namespace
- a namespace that contains GUI objects, only if the current namespace is the namespace's parent in the saved `⎕SE`

## Result

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is an empty vector, `0⍴⊂''`.

## Destination

`⎕CY` copies the objects into the namespace in which it runs. Each copied object replaces any object of the same name there, whatever its kind. If a function on the stack localises a name, the copy is assigned to the local name, and the global object of that name is unchanged.

If a name to be copied is a label of a suspended function, `⎕CY` signals `DOMAIN ERROR`. Objects named before it might already have been copied by then.

<h3 class="example">Example</h3>

`Show` localises `DISPLAY`:

```apl
      ∇ Show;DISPLAY
        'DISPLAY'⎕CY'util'
        DISPLAY 1 2 3
      ∇
      Show
┌→────┐
│1 2 3│
└~────┘
      ⎕NC'DISPLAY'
0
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
      'DISPLAY'⎕CY'util'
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

### Suspended Functions in the Saved Workspace

If a function is suspended in the saved workspace, a name that the function localises is copied with its local value, and a label of the function is copied as a variable whose value is the label's line number.

## Dependent Objects

If a copied object depends on an object that is not copied, `⎕CY` also copies the object that it depends on, without a name. The copy is then hidden. This applies to:

- an instance of a class that is not copied
- a class whose base class is not copied
- an array or namespace that contains a reference to a namespace that is not copied

A hidden copy can be confusing if the active workspace has an object with the same name as the hidden copy. For example, a copied instance can appear to be an instance of a visible class, but is an instance of the hidden class, which might behave differently.

A class copied without its base class uses the hidden copy of the base class until the class is fixed again, for example, after editing it. Then, if the active workspace has a class with the name of the base class, that class becomes the base class, and the behaviour of the class changes if the two base classes differ. Otherwise, the base class cannot be found, and an attempt to create an instance of the class signals `DOMAIN ERROR`.

<h3 class="example">Example</h3>

The workspace `newbase` contains a class `Base` and an instance `b` of it. The active workspace has a different class named `Base`, but the copied `b` is an instance of the hidden copy:

```apl
      :Class Base
          ∇ R←Who
            :Access Public
            R←'new'
          ∇
      :EndClass
      b←⎕NEW Base
      )SAVE newbase
newbase.dws ⍝ saved Wed Dec  2 13:04:18 2026
      )CLEAR
clear ws
      :Class Base
          ∇ R←Who
            :Access Public
            R←'old'
          ∇
      :EndClass
      'b'⎕CY'newbase'
      b.Who
new
      (⎕NEW Base).Who
old
```

## Referenced Classes

If the active workspace contains a class that uses a copied class as its base class, or includes a copied namespace with `:Include`, the class keeps using the original definition until it is fixed again.

<h3 class="example">Example</h3>

This continues the [previous example](#dependent-objects). `Derived` keeps using the original `Base` after `Base` has been copied from `newbase`:

```apl
      :Class Derived: Base
      :EndClass
      'Base'⎕CY'newbase'
      (⎕NEW Derived).Who
old
      ⎕FIX ⎕SRC Derived
      (⎕NEW Derived).Who
new
```

## Restrictions

A GUI object can be copied only into a namespace that is a suitable parent for it. For example, a Group object can be copied only into a Form, SubForm, or Group.

When copying between the Classic and Unicode editions, `⎕CY` signals `TRANSLATION ERROR` if any object in the workspace fails the conversion between Unicode and [`⎕AV`](av.md) indices described under [Character Representation](avu.md#character-representation), whether that object is named in `X` or not.

If the active workspace becomes full during copying, `⎕CY` signals `WS FULL`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕CY CY
</div>
