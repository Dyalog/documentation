---
search:
  boost: 2
---

# <span>.NET Exception</span> `R←⎕EXCEPTION`{{key}}

This is a system constant that refers to the most recent exception thrown by a Microsoft .NET object. The exception is an instance of the [.NET class](../../dotnet-interface-guide/dotnet-classes/index.md) `System.Exception`, or of a class derived from it.

<h2 class="example">Example</h2>

```apl
      ⎕USING←'System'
      DT←⎕NEW DateTime (100000 0 0)
EXCEPTION: Year, Month, and Day parameters describe an un-representable DateTime.
      DT←⎕NEW DateTime(100000 0 0)
         ∧
      ⎕EXCEPTION.Message
Year, Month, and Day parameters describe an un-representable DateTime.
      ⎕EXCEPTION.GetType.FullName
System.ArgumentOutOfRangeException
```

## Members

The members of `R` are the properties and methods of its class. The properties that every exception has are described in these sections, and a derived class can add others, such as `ParamName` for `System.ArgumentOutOfRangeException`. Before any exception, and after [`⎕SIGNAL 0`](signal-reset.md) or [`)RESET`](../system-commands/reset.md), `R` is a .NET null, which has no members. The examples in these sections continue the opening example.

### `Data`

`Data` is a dictionary of further information about the exception, which is often empty.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.Data.Count
0
```

### `HelpLink`

`HelpLink` is the address of a help file or web page about the exception, as a character vector, or [`⎕NULL`](null.md) if there is none.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.HelpLink
[Null]
```

### `HResult`

`HResult` is the numeric code of the exception, as an integer.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.HResult
¯2146233086
```

### `InnerException`

`InnerException` is the exception that caused this exception, or `⎕NULL` if there is none.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.InnerException
[Null]
```

### `Message`

`Message` is the message that describes the exception, as a character vector. The Session reports the error with `Message` after the event message `EXCEPTION` and a colon.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.Message
Year, Month, and Day parameters describe an un-representable DateTime.
```

### `Source`

`Source` is the name of the application or object that caused the exception, as a character vector. Unless it is set when the exception is thrown, it is the name of the assembly in which the exception was thrown.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.Source
System.Private.CoreLib
```

### `StackTrace`

`StackTrace` is the .NET call stack at the point where the exception was thrown, as a character vector, with the calls separated by line feeds.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.StackTrace
   at System.DateTime..ctor(Int32 year, Int32 month, Int32 day)
   at System.Reflection.MethodBaseInvoker.InterpretedInvoke_Constructor(Object obj, IntPtr* args)
   at System.Reflection.MethodBaseInvoker.InvokeDirectByRefWithFewArgs(Object obj, Span`1 copyOfArgs, BindingFlags invokeAttr)
```

### `TargetSite`

`TargetSite` is the method that threw the exception, as an instance of the .NET class `System.Reflection.MethodBase`.

<h4 class="example">Example</h4>

```apl
      ⎕EXCEPTION.TargetSite.Name
ThrowArgumentOutOfRange_BadYearMonthDay
```

## Exceptions as Events

A .NET exception is event `90`. When one is thrown, [`⎕DMX.EN`](dmx.md#en) is `90`, and [`⎕DMX.Message`](dmx.md#message) refers to `⎕EXCEPTION`:

```apl
      ⎕DMX.EN
90
      ⎕DMX
 EM       EXCEPTION
 Message  A .NET exception has occurred. Check ⎕EXCEPTION for details
```

[`⎕SIGNAL`](signal-default.md#net-exceptions) with event number `90` and an exception object as its left argument throws that exception, which `⎕EXCEPTION` then refers to.

`⎕EXCEPTION` is not preserved when a workspace is saved and then loaded in another interpreter session.

## Display Form

`⎕EXCEPTION` is displayed as the result of its `ToString` method, which gives the name of its class and its [`Message`](#message), followed by its [`StackTrace`](#stacktrace). Before any exception, `⎕EXCEPTION` is a .NET null, which is displayed as `(NULL)`.

<h3 class="example">Example</h3>

```apl
      ⎕EXCEPTION
System.ArgumentOutOfRangeException: Year, Month, and Day parameters describe an un-representable DateTime.
   at System.DateTime..ctor(Int32 year, Int32 month, Int32 day)
   at System.Reflection.MethodBaseInvoker.InterpretedInvoke_Constructor(Object obj, IntPtr* args)
   at System.Reflection.MethodBaseInvoker.InvokeDirectByRefWithFewArgs(Object obj, Span`1 copyOfArgs, BindingFlags invokeAttr)
      ⎕SIGNAL 0
      ⎕EXCEPTION
(NULL)
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕EXCEPTION EXCEPTION
</div>
