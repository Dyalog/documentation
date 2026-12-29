---
search:
  boost: 2
---

# <span>Edit Objects</span> `{R}←{X}⎕ED Y`{{key}}

This function opens the objects named in `Y` in the Editor.

<h2 class="example">Example</h2>

An Edit window opens on the character vector `Greeting`:

```apl
      Greeting←'Hello World'
      ⎕ED 'Greeting'
```

## Right Argument

`Y` is the names, as a character scalar or vector containing one name, a character matrix with one name in each row, or a vector of character vectors with one name in each item. A name can include a namespace path, for example, `a.b.c.Foo`.

`⎕ED` ignores a name that is not valid, a name whose namespace does not exist, and the name of an object that cannot be edited, such as a [locked](lock.md) function.

## Left Argument

`X` specifies the type of each new object, that is, each name in `Y` that has no value. It is a character vector with one character for each name, or a character scalar for all of them:

|`X`|Type of new object|
|:---:|---|
|`∇`<br><small>(default)</small>|Function or operator|
|`→`|Character vector|
|`∊`|Vector of character vectors|
|`-`|Character matrix|
|`⍟`|Namespace script|
|`○`|Class script|
|`∘`|Interface|
|`⋄`|Array, in array notation|

In array notation, the new array can have any type and structure. For a name that has a value, `⎕ED` ignores `X`, except that `⋄` opens an existing array in array notation.

<h3 class="example">Example</h3>

An Edit window opens on a new vector of character vectors, `Lines`, and on `Greeting` in array notation:

```apl
      '∊⋄' ⎕ED 'Lines' 'Greeting'
```

## Result

If `⎕ED` is called in the Session, it returns immediately, while the Edit windows stay open. The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is an empty character vector. The cursor is in the first of the Edit windows, but the user can move to the Session window, or to any other open window.

If `⎕ED` is called in a defined function or operator, it returns only when the user has closed all the Edit windows that it opened. Until then, the user is restricted to those windows, and cannot move to the Session window. In the terminal (tty) interface, each Edit window fills the screen. The shy result `R` is the names of the objects that were fixed while the windows were open, in the same form as `Y`.

<h3 class="example">Example</h3>

The user changes `Greeting` and closes its Edit window, then closes the window on `Lines` without fixing it:

```apl
      ∇ R←EditBoth
        R←⎕ED 'Greeting' 'Lines'
      ∇
      ⎕←EditBoth
 Greeting
```

To open Edit windows from a function without waiting for the user, run `⎕ED` in a new thread, as in `⎕ED&Y`. `⎕ED` then returns immediately, as in the Session, and the function continues while the Edit windows stay open. The thread ends at once, without a result. This applies only when `⎕ED` itself is the operand of [_spawn_ (`&`)](../primitive-operators/spawn.md). In a function that runs in another thread, such as `{⎕ED ⍵}&Y`, `⎕ED` waits as in any other function.

<h3 class="example">Example</h3>

```apl
      ∇ OpenGreeting
        ⎕ED&'Greeting'
        ⎕←'Greeting is open'
      ∇
      OpenGreeting
Greeting is open
```

## Variant Options

`⎕ED` supports two variant options, `ReadOnly` and `EditName`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator, summarised in [](#variantoptionsfored), and described in detail beneath it. There is no principal option.

Table: Variant options for `⎕ED` { #variantoptionsfored }

|Variant Option|Value|Effect|
|---|:---:|---|
|[`ReadOnly`](#variant-option-readonly)|`0`<br><small>(default)</small>|The Edit windows can be changed|
|_-  -_|`1`|The Edit windows are read-only|
|[`EditName`](#variant-option-editname)|`'Default'`<br><small>(default)</small>|The user can open other Edit windows only if `⎕ED` is called in the Session|
||`'Allow'`|The user can open other Edit windows|
|_-  -_|`'Disallow'`|The user cannot open other Edit windows|

### Variant Option: `ReadOnly`

The `ReadOnly` variant option (a Boolean) specifies whether the Edit windows are read-only. The default is `0`.

If `ReadOnly` is `1`, the Edit windows, and all the Edit windows opened from them, are read-only. If `ReadOnly` is `0`, an Edit window whose content cannot be changed, such as a derived function, is still read-only.

<h4 class="example">Example</h4>

```apl
      (⎕ED⍠'ReadOnly' 1)'Greeting'
```

### Variant Option: `EditName`

The `EditName` variant option specifies whether the user can open another Edit window by double-clicking a name in an Edit window. In the terminal (tty) interface, the user does this with the Edit key, with the cursor on the name. The default is `'Default'`.

|`EditName`|`⎕ED` called in the Session|`⎕ED` called in a function|
|---|---|---|
|`'Default'`<br><small>(default)</small>|Allow|Disallow|
|`'Allow'`|Allow|Allow|
|`'Disallow'`|Disallow|Disallow|

In an application, opening other windows can be undesirable. For example, if a user double-clicks _Hello_ in an Edit window on `Greeting`, an Edit window opens on `Hello`, as a new function if `Hello` is undefined. If the Edit window can be changed, the user can also type any name, and double-click it.

<h4 class="example">Example</h4>

`Greeting` is read-only, and double-clicking _Hello_ or _World_ does not open another Edit window:

```apl
      (⎕ED⍠('ReadOnly' 1)('EditName' 'Disallow'))'Greeting'
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕ED ED
</div>
