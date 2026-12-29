---
search:
  boost: 2
---

# <span>Dequeue and Process Events</span> `{R}←⎕DQ Y`{{key}}

This function waits for events on the objects that `Y` names, and processes them until one of the conditions under [Result](#result) ends it.

Most objects exist on the Microsoft Windows operating system only. The exceptions are [`Timer`](../../object-reference/objects/timer.md) and [`TCPSocket`](../../object-reference/objects/tcpsocket.md) objects, which exist on all platforms, and [`HTMLRenderer`](../../object-reference/objects/htmlrenderer.md) objects, which exist on any platform on which a GUI is available.

<h2 class="example">Example</h2>

The [`Timer`](../../object-reference/methodorevents/timer.md) event of `T` has the action `1`, which ends `⎕DQ`:

```apl
      'T'⎕WC'Timer'('Interval' 100)('Event' 'Timer' 1)
      ⎕←⎕DQ'T'
┌─┬─────┐
│T│Timer│
└─┴─────┘
```

## Right Argument

`Y` identifies the objects whose events are processed, as a name, a reference, or a vector of names and references. Each object must be an existing top-level object of one of these types:

- [`Root`](../../object-reference/objects/root.md)
- [`Form`](../../object-reference/objects/form.md)
- [`Locator`](../../object-reference/objects/locator.md)
- [`FileBox`](../../object-reference/objects/filebox.md)
- [`MsgBox`](../../object-reference/objects/msgbox.md)
- [`PropertySheet`](../../object-reference/objects/propertysheet.md)
- [`TCPSocket`](../../object-reference/objects/tcpsocket.md)
- [`Timer`](../../object-reference/objects/timer.md)
- [`Clipboard`](../../object-reference/objects/clipboard.md)
- [`Menu`](../../object-reference/objects/menu.md), as a pop-up menu

The children of these objects are included. Other objects do not respond to the user while `⎕DQ` runs.

If `Y` is `#`, `'#'`, or `'.'`, `⎕DQ` processes events for all the objects that the current thread owns, including those that it creates while `⎕DQ` runs. The Root object is owned by thread `0`, and its events are therefore reported only to thread `0`.

If `Y` is empty, it identifies the object that is the current namespace, which must be one of the types above.

Any other value of `Y` signals `DOMAIN ERROR`.

## Actions

Each event of an object has an action, which the object's [`Event`](../../object-reference/properties/event.md) property sets, and which determines how `⎕DQ` processes the event. The action is one of those in the following sections. Its default is `0`.

### Standard Processing

With the action `0`, `⎕DQ` performs the standard processing for the object and event. For example, the standard processing of a [`KeyPress`](../../object-reference/methodorevents/keypress.md) event in an [`Edit`](../../object-reference/objects/edit.md) object shows the character.

<h4 class="example">Example</h4>

The standard processing of a [`Close`](../../object-reference/methodorevents/close.md) event deletes the object. [`⎕NQ`](nq.md) queues a `Close` event, which `⎕DQ` processes. `⎕DQ` then ends, because `T` no longer exists:

```apl
      'T'⎕WC'Timer'('Interval' 60000)
      ⎕NQ'T' 'Close'
      ⎕DQ'T'
      ⎕NC'T'
0
```

### Disabled Event

With the action `¯1`, the event is disabled. The standard processing is not performed, or in some cases is reversed.

<h4 class="example">Example</h4>

`1∘⎕NQ` processes the `Close` event as `⎕DQ` would, but `T` is not deleted:

```apl
      'T'⎕WC'Timer'('Interval' 60000)('Event' 'Close' ¯1)
      1 ⎕NQ'T' 'Close'
      ⎕NC'T'
9
```

### Termination

With the action `1`, `⎕DQ` ends, and returns the [event message](#result).

<h4 class="example">Example</h4>

Event `1001` is an event of your own, which `⎕NQ` generates with a parameter:

```apl
      'T'⎕WC'Timer'('Interval' 60000)('Event' 1001 1)
      ⎕NQ'T' 1001 'done'
      ⎕←⎕DQ'T'
┌─┬────┬────┐
│T│1001│done│
└─┴────┴────┘
```

### Callback Function

With the action `'fn'` or `'fn' A`, where `A` is any array, `⎕DQ` calls the callback function `fn` before the standard processing. The callback function receives the event message as its right argument, and `A`, if it is given, as its left argument. Its result determines the standard processing that follows:

|Result|Standard processing|
|------|-------------------|
|No result, or `1`|Performed|
|`0`|Not performed, or in some cases reversed|
|The event message with changed parameters|Performed with the changed parameters. For example, a callback function for `KeyPress` events can convert lowercase characters to uppercase.|

<h4 class="example">Example</h4>

`Tick` deletes `T` on the third `Timer` event, which ends `⎕DQ`:

```apl
      n←0
      ∇ Tick msg
        n+←1
        :If n=3
            ⎕EX'T'
        :EndIf
      ∇
      'T'⎕WC'Timer'('Interval' 50)('Event' 'Timer' 'Tick')
      ⎕DQ'T'
      n
3
```

### Expression

With the action `'⍎expr'`, `⎕DQ` performs the standard processing, and then executes the expression `expr`. The standard processing cannot be changed or prevented.

<h4 class="example">Example</h4>

```apl
      'T'⎕WC'Timer'('Interval' 50)('Event' 'Timer' '⍎⎕EX''T''')
      ⎕DQ'T'
      ⎕NC'T'
0
```

### Callback Function in a New Thread

With the action `'fn&'` or `'fn&' A`, where `A` is any array, `⎕DQ` performs the standard processing, and then calls the callback function `fn` in a new thread, as [_spawn_ (`&`)](../primitive-operators/spawn.md) does. The standard processing cannot be changed or prevented.

<h4 class="example">Example</h4>

`Report` runs in thread `1`:

```apl
      ∇ Report msg
        ⎕←'Thread',⎕TID
        ⎕EX'T'
      ∇
      'T'⎕WC'Timer'('Interval' 50)('Event' 'Timer' 'Report&')
      ⎕DQ'T'
Thread 1
```

## Result

`⎕DQ` ends, and returns the [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R`, in these cases:

- An event whose action is `1` occurs. `R` is then the event message, a nested vector whose first element identifies the object, as its name or a reference to it, and whose second element is the event, as its name or number. Further elements depend on the event, and are described for each event in the _Object Reference_.
- All the objects that `Y` names are deleted, for example, with [`⎕EX`](ex.md), on exit from a function that localises their names, or by closing a form. `R` is then an empty character vector.
- `Y` names a modal object, such as a `MsgBox`, `FileBox`, or `Locator`, and the user has finished with it, for example, by pressing an **OK** button or closing it. With the default actions, `R` is then an empty character vector.

`⎕DQ` signals `VALUE ERROR` if it calls a callback function that is not defined.

<h3 class="example">Example</h3>

Under Microsoft Windows, `⎕DQ` shows this message box, and ends when you click **OK**:

```apl
      'M'⎕WC'MsgBox' 'Title' 'Text'
      ''≡⎕DQ'M'
1
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕DQ DQ
</div>
