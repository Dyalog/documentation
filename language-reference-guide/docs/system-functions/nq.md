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
|`3⊃Y` onwards|The parameters of the event or method|

If `1⊃Y` does not identify an existing object, `⎕NQ` signals `VALUE ERROR`. An event or method that the object does not have signals `DOMAIN ERROR`.

For a standard event, the parameters must have the structure that the _Object Reference_ gives for the event. Further elements are accepted, but are not recommended, because Dyalog Ltd might extend the event message in a future release. Any number that is not a standard event can be used as an event of your own, with any parameters, but the numbers `0` to `1000` are reserved for future extensions.

## Left Argument

`X` is optional, and determines how the event is processed:

|`X`|Processing|Result `R`|
|---|----------|----------|
|`0` <small>(default)</small>|The event is added to the end of the event queue, and `⎕DQ` processes it when it reaches the front.|An empty character vector|
|`1`|The event is processed immediately, as `⎕DQ` would process it. For example, a callback function attached to the event is called. Any events that it generates, such as a `GotFocus` event that a `KeyPress` event causes, are added to the event queue. A thread cannot use `1∘⎕NQ` to send an event to another thread.|The event message, as the callback function returned it|
|`2`|For an event, the standard processing is performed immediately, but no callback function is called. For a method, the method is invoked.|A value that depends on the event, or the result of the method|
|`3`|A method of an OLE control is invoked.|The result of the method|
|`4`|An `ActiveXControl` object signals an event to its host application.|The result that the host application returns, which depends on the event|

The result `R` is [shy](../../programming-reference-guide/introduction/results.md#shy-results).

<h3 class="example">Examples</h3>

`Extra` adds an element to the event message, and `1∘⎕NQ` returns the event message that `Extra` returns:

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

The Root object has a method [`GetEnvironment`](../../object-reference/methodorevents/getenvironment.md), which reports the value of a configuration parameter, here [**MAXWS**](../../windows-installation-and-configuration-guide/configuration-parameters/maxws.md) at its default value:

```apl
      ⎕←2 ⎕NQ'.' 'GetEnvironment' 'MAXWS'
256M
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕NQ NQ
</div>
