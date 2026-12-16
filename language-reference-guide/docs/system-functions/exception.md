---
search:
  boost: 2
---

# <span>.NET Exception</span> `R←⎕EXCEPTION`{{key}}

This is a system constant that refers to the most recent exception thrown by a Microsoft .NET object. The exception is an instance of the .NET class `System.Exception`, or of a class derived from it.

<h2 class="example">Example</h2>

```apl
      ⎕USING←'System'
      DT←⎕NEW DateTime (100000 0 0)
EXCEPTION: Year, Month, and Day parameters describe an un-representable DateTime.
      DT←⎕NEW DateTime(100000 0 0)
         ∧
      ⎕EXCEPTION.Message
Year, Month, and Day parameters describe an un-representable DateTime.
      ⎕EXCEPTION.GetType
System.ArgumentOutOfRangeException
```

## Result

`R` is a reference to the exception object. Its properties include these character vectors:

|Name|Value|
|----|-----|
|`Message`|The error message|
|`Source`|The name of the .NET assembly or namespace in which the exception was thrown|
|`StackTrace`|The .NET call stack at the point where the exception was thrown|

When a .NET exception is thrown, [`⎕EN`](en.md) is `90`, and [`⎕DMX.Message`](dmx.md#members) refers to `⎕EXCEPTION`:

```apl
      ⎕EN
90
      ⎕DMX
 EM       EXCEPTION
 Message  A .NET exception has occurred. Check ⎕EXCEPTION for details
```

Before any exception, and after [`⎕SIGNAL 0`](signal-reset.md) or [`)RESET`](../system-commands/reset.md), `R` refers to no object, which is displayed as `(NULL)` and has no members. `R` is then not [`⎕NULL`](null.md).

[`⎕SIGNAL`](signal-default.md#net-exceptions) with event number `90` and an exception object as its left argument throws that exception, which `⎕EXCEPTION` then refers to.

`⎕EXCEPTION` is not preserved when a workspace is saved and then loaded in another interpreter session.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕EXCEPTION EXCEPTION
</div>
