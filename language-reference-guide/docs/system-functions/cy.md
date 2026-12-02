---
search:
  boost: 2
---

# <span>Copy Objects from Workspace</span> `{R}←{X}⎕CY Y`{{key}}

`⎕CY` copies objects from a saved workspace into the active workspace, as the system command [`)COPY`](../system-commands/copy.md) does.

<h2 class="example">Example</h2>

The examples on this page copy from the workspace `lib`, which is saved here:

```apl
      ∇ R←Ten
        R←10
      ∇
      Avg←{(+/⍵)÷≢⍵}
      X←1 2 3
      ns←(v:'inner')
      r←ns
      ⎕IO←0
      )SAVE lib
lib.dws ⍝ saved Wed Dec  2 07:32:38 2026
      )CLEAR
clear ws
      'Avg'⎕CY'lib'
      Avg 1 2 3 4
2.5
```

## Right Argument

`Y` is the name of a saved workspace, as a character scalar or vector, following the [rules for workspace names](../../programming-reference-guide/introduction/workspaces.md). If the name has no extension, the extension given by the [**WSEXT**](../../windows-installation-and-configuration-guide/configuration-parameters/wsext.md) configuration parameter is implied. If the name has no directory, the [**WSPATH**](../../windows-installation-and-configuration-guide/configuration-parameters/wspath.md) configuration parameter determines where the workspace is searched for.

`Y` can also name a session file, from which objects can be copied with [some restrictions](../system-commands/copy.md#copying-objects-from-session-files).

If `Y` does not identify a workspace that can be read, `⎕CY` signals `DOMAIN ERROR: Workspace not found`. If it identifies a file that is not a workspace, `⎕CY` signals `DOMAIN ERROR: Not a workspace`. Any other value of `Y` signals `DOMAIN ERROR`.

## Left Argument

`X` is optional, and is the names of the objects to copy, as a character scalar or vector containing one name, a character matrix with one name in each row, or a vector of character vectors. A simple character vector is always one name. This means that `'Avg X'` names a single object, `Avg X`, which cannot exist.

If `X` is omitted, `⎕CY` copies every object in the workspace: functions, operators, variables, namespaces, classes, and instances. System variables are copied only if they are named in `X`.

If any name in `X` does not identify an object in the workspace, `⎕CY` signals `DOMAIN ERROR: Name not found` and copies nothing.

<h3 class="example">Examples</h3>

`⎕IO` is `0` in `lib`, but `⎕CY` without `X` leaves `⎕IO` unchanged:

```apl
      ⎕CY'lib'
      ⎕NL ⍳9
Avg
Ten
X  
ns 
r  
      ⎕IO
1
      '⎕IO'⎕CY'lib'
      ⎕IO
0
```

Several names need a nested vector or a matrix:

```apl
      'Avg' 'X'⎕CY'lib'
      'Avg X'⎕CY'lib'
DOMAIN ERROR: Name not found
      'Avg X'⎕CY'lib'
             ∧
```

### Names in Namespaces

A name in `X` can be the path to an object in a namespace, such as `'ns.v'` or `'#.ns.v'`. The object is copied under its own name, `v`, into the namespace in which `⎕CY` runs, as described under [Destination](#destination).

<h4 class="example">Example</h4>

```apl
      'ns.v'⎕CY'lib'
      v
inner
```

## Result

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is an empty vector, `0⍴⊂''`.

## Destination

`⎕CY` copies the objects into the namespace in which it runs. Each copied object replaces any object of the same name there, whatever its kind. If a function on the stack localises the name, the copy is assigned to the local name, and the global object of that name is unchanged.

If a name to be copied is a label of a suspended function, `⎕CY` signals `DOMAIN ERROR: Name not copied`.

<h3 class="example">Examples</h3>

```apl
      a←()
      'X'a.⎕CY'lib'
      a.X
1 2 3
```

`Local` localises `X`:

```apl
      X←'global'
      ∇ Local;X
        'X'⎕CY'lib'
        ⎕←X
      ∇
      Local
1 2 3
      X
global
```

### Functions on the Stack

If a copied function replaces a function that is running or suspended, the name refers to the copied function, while the replaced function stays on the stack until it completes.

<h4 class="example">Example</h4>

The suspended `Ten` runs to completion after `Ten` has been copied from `lib`:

```apl
      ∇ R←Ten
        R←Y
      ∇
      Ten
VALUE ERROR: Undefined name: Y
Ten[1] R←Y
         ∧
      'Ten'⎕CY'lib'
      Ten
10
      )SI
#.Ten[1]*
      Y←5
      →⎕LC
5
```

### Suspended Functions in the Saved Workspace

If a function is suspended in the saved workspace, `⎕CY` copies the object that each name refers to there. A name that the function localises refers to its local value, and a label of the function is copied as a variable whose value is the label's line number.

## Dependent Objects

If a copied object refers to an object that is not copied, `⎕CY` also copies the object that it refers to, unnamed and hidden. This applies to:

- an instance of a class that is not copied
- a class whose base class is not copied
- an array or namespace that contains a reference to a namespace that is not copied

Unlike `)COPY`, `⎕CY` does not report the hidden copy. A hidden copy has the same consequences as after `)COPY`, which are described under [Dependent Objects](../system-commands/copy.md#dependent-objects). Similarly, a class that uses a copied class as its base class, or includes it with `:Include`, keeps using the original definition until it is fixed again, as described under [Referenced Objects](../system-commands/copy.md#referenced-objects).

<h3 class="example">Example</h3>

`r` refers to `ns`, which is copied unnamed:

```apl
      'r'⎕CY'lib'
      ⎕NL ⍳9
r
      r.v
inner
```

## Restrictions

A GUI object can be copied only into a namespace that is a suitable parent for it. For example, a Group object can be copied only if the current namespace is a Form, SubForm, or Group.

When copying between the Classic and Unicode editions, `⎕CY` signals `TRANSLATION ERROR` if any object in the workspace fails the conversion between Unicode and [`⎕AV`](av.md) indices described under [Character Representation](avu.md#character-representation), whether that object is named in `X` or not.

If the active workspace becomes full during copying, `⎕CY` signals `WS FULL`.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕CY CY
</div>
