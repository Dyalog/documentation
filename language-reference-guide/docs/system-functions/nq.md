---
search:
  boost: 2
---

# <span>Enqueue Event</span> `{R}←{X}⎕NQ Y`{{key}}

This function generates an event, or invokes a method of an object. Events usually occur as a result of user action or of communication with other applications, and are added to the event queue, from which [`⎕DQ`](dq.md) processes them. `⎕NQ` generates an event under program control, as [`⎕SIGNAL`](signal.md) does for an error.

Most objects exist on the Microsoft Windows operating system only. The exceptions are [`Timer`](../../object-reference/objects/timer.md) and [`TCPSocket`](../../object-reference/objects/tcpsocket.md) objects, which exist on all platforms, and [`HTMLRenderer`](../../object-reference/objects/htmlrenderer.md) objects, which exist on any platform on which a GUI is available.

<h2 class="example">Example</h2>

Event `1001` of `T` has the action `1`, which ends `⎕DQ` with the event message:

```apl
      'T'⎕WC'Timer'('Interval' 60000)('Event' 1001 1)
      ⎕NQ'T' 1001 'done'
      ⎕←⎕DQ'T'
┌─┬────┬────┐
│T│1001│done│
└─┴────┴────┘
```

## Right Argument

`Y` is an event message, as a nested vector:

|Element|Contents|
|-------|--------|
|`1⊃Y`|The object, as its name or a reference to it|
|`2⊃Y`|The event, as its name or number, or the name of a method|
|`2↓Y`|The parameters of the event or method|

If `1⊃Y` does not identify an existing object, `⎕NQ` signals `VALUE ERROR`. An event or method that the object does not have signals `DOMAIN ERROR`.

For a standard event, the parameters must have the structure that the _Object Reference_ gives for the event. If they do not, `⎕NQ` signals `DOMAIN ERROR`. Further elements are accepted, but are not recommended, because Dyalog Ltd might extend the event message in a future release. Any number that is not a standard event can be used as an event of your own, with any parameters, but the numbers `0` to `1000` are reserved for future extensions.

## Left Argument

`X` is optional, and selects one of the [actions](#actions). Its default is `0`.

## Result

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` depends on `X`, as described for each of the [actions](#actions).

## Actions

### Queued Event (`X=0`)

With `X` of `0`, the event is added to the end of the event queue, and `⎕DQ` processes it when it reaches the front of the queue. `R` is an empty character vector.

<h4 class="example">Example</h4>

The standard processing of a [`Close`](../../object-reference/methodorevents/close.md) event deletes the object, but only when `⎕DQ` processes the event:

```apl
      'T'⎕WC'Timer'('Interval' 60000)
      ⎕NQ'T' 'Close'
      ⎕NC'T'
9
      ⎕DQ'T'
      ⎕NC'T'
0
```

### Immediate Processing (`X=1`)

With `X` of `1`, the event is processed immediately, as `⎕DQ` would process it. For example, a callback function attached to the event is called. Any events that the processing generates, such as a [`GotFocus`](../../object-reference/methodorevents/gotfocus.md) event that a [`KeyPress`](../../object-reference/methodorevents/keypress.md) event causes, are added to the event queue. A thread cannot use `1∘⎕NQ` to send an event to another thread.

`R` is the event message, as the callback function returned it.

<h4 class="example">Example</h4>

`Extra` adds an element to the event message:

```apl
      ∇ R←Extra msg
        R←msg,⊂'extra'
      ∇
      'T'⎕WC'Timer'('Interval' 60000)('Event' 'Timer' 'Extra')
      ⎕←1 ⎕NQ'T' 'Timer'
┌───┬─────┬─────┐
│#.T│Timer│extra│
└───┴─────┴─────┘
```

### Standard Processing or Method Invocation (`X=2`)

With `X` of `2`, an event gets its standard processing immediately, but no callback function is called, and `R` is a value that depends on the event. A method is invoked, and `R` is its result.

<h4 class="example">Examples</h4>

`T` is deleted, but `Bye` is not called:

```apl
      ∇ Bye msg
        ⎕←'Bye'
      ∇
      'T'⎕WC'Timer'('Interval' 60000)('Event' 'Close' 'Bye')
      ⎕←2 ⎕NQ'T' 'Close'
1
      ⎕NC'T'
0
```

The [`Root`](../../object-reference/objects/root.md) object has a method [`GetEnvironment`](../../object-reference/methodorevents/getenvironment.md), which reports the value of a configuration parameter, here [**MAXWS**](../../windows-installation-and-configuration-guide/configuration-parameters/maxws.md) at its default value:

```apl
      ⎕←2 ⎕NQ # 'GetEnvironment' 'MAXWS'
256M
```

### OLE Control Method (`X=3`)

With `X` of `3`, a method of an OLE control, an instance of an [`OCXClass`](../../object-reference/objects/ocxclass.md) object, is invoked, and `R` is its result, if it has one. `X` of `2` does not invoke the methods of an OLE control.

<h4 class="example">Example</h4>

Under Microsoft Windows, the WebBrowser control stores a value with its `PutProperty` method, which has no result, and returns it with its `GetProperty` method:

```apl
      'BROWSER'⎕WC'OCXClass' 'Shell.Explorer.2'
      'F'⎕WC'Form' 'OLE test'
      'F.B'⎕WC'BROWSER'
      3 ⎕NQ F.B 'PutProperty' 'Greeting' 'Hello'
      ⎕←3 ⎕NQ F.B 'GetProperty' 'Greeting'
Hello
```

### Event for an ActiveX Host (`X=4`)

With `X` of `4`, an [`ActiveXControl`](../../object-reference/objects/activexcontrol.md) object signals an event to its host application, and `R` is the result that the host application returns, which depends on the event. The [Dual Control Tutorial](../../interface-guide/activex-control/dual-control-tutorial.md) uses `4∘⎕NQ` in an ActiveX control that it builds.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NQ NQ
</div>
