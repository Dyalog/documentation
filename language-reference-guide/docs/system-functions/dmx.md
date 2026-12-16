---
search:
  boost: 2
---

# <span>Extended Diagnostic Message</span> `R←⎕DMX`{{key}}

This is a system constant that refers to a namespace whose members describe the most recent error in the current thread.

<h2 class="example">Example</h2>

```apl
      ÷0
DOMAIN ERROR: Divide by zero
      ÷0
      ∧
      ⎕DMX
 EM       DOMAIN ERROR
 Message  Divide by zero
```

## Members

The members of `⎕DMX` are properties (name class `2.6`), and assigning to one of them signals `DOMAIN ERROR`. `⎕DMX` itself cannot be assigned or localised. Dyalog Ltd might add members in a future release.

Before any error, and after [`⎕SIGNAL 0`](signal-reset.md) or [`)RESET`](../system-commands/reset.md), each member has the clean-state value that its section gives. The examples in these sections continue the opening example.

### `Category`

`Category` is the category of the error, as a character vector, such as `'General'` or `'Component file system'`. Its clean-state value is `''`, and it is also empty for an error that has no category, such as `WS FULL` or an event that [`⎕SIGNAL`](signal.md) generates.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.Category
General
```

### `DM`

`DM` is the three lines that report the error, as a three-element vector of character vectors:

|Element|Contents|
|----|--------|
|`1⊃⎕DMX.DM`|The event message, as [`EM`](#em) gives it|
|`2⊃⎕DMX.DM`|The statement in which the error occurred, preceded by the name of the function and the line number, or by six spaces for a statement in the Session|
|`3⊃⎕DMX.DM`|A caret (`∧`), preceded by spaces, that marks where in the statement the error occurred|

Its clean-state value is an empty numeric vector.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.DM
┌────────────┬────────┬───────┐
│DOMAIN ERROR│      ÷0│      ∧│
└────────────┴────────┴───────┘
```

### `EM`

`EM` is the event message, such as `'DOMAIN ERROR'`, as a character vector. This is the message that [`⎕EM`](em.md) gives for [`EN`](#en). The Session reports the error with `EM`, followed by a colon and [`Message`](#message) if `Message` is not empty, and by the third element of [`OSError`](#oserror) if the operating system reported the error. Its clean-state value is `''`.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.EM
DOMAIN ERROR
```

### `EN`

`EN` is the event number, as an integer. The event numbers are listed under [`⎕TRAP`](trap.md). Its clean-state value is `0`.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.EN
11
```

### `ENX`

`ENX` is the sub-error number, as an integer, which identifies [`Message`](#message) within [`Category`](#category). Its clean-state value is `0`, and it is also `0` for an error that has no category.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.ENX
1
```

### `HelpURL`

`HelpURL` is the address of a web page that describes the error, as a character vector, which depends on [`Category`](#category) and [`ENX`](#enx). Its clean-state value is `''`, and it is also empty for an error that has no category.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.HelpURL
https://docs.dyalog.com/dmx/21.0/General/1
```

### `InternalLocation`

`InternalLocation` is the location in the interpreter's source code where the error was detected, as a two-element vector of the file name and the line number. This location can help Dyalog Ltd to investigate an issue, and depends on the [version of the interpreter](system.md#executableversion). Its clean-state value is `'' 0`.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.InternalLocation
┌─────────┬───┐
│scalm.cpp│356│
└─────────┴───┘
```

### `Message`

`Message` is further information about the error, as a character vector. The Session reports the error with `Message` after [`EM`](#em) and a colon. Its clean-state value is `''`, and it is also empty for an error that has no further information, such as `WS FULL`.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.Message
Divide by zero
```

### `OSError`

`OSError` is the error that the operating system or a child process reported, as a three-element vector:

|Element|Contents|
|----|--------|
|`1⊃⎕DMX.OSError`|How the error was obtained: `0` – from the C library's `errno`, `1` – from the Microsoft Windows `GetLastError()` function, or `2` – as the exit status of a child process|
|`2⊃⎕DMX.OSError`|The error number|
|`3⊃⎕DMX.OSError`|The description of the error that the operating system gives, as a character vector|

When the interpreter detects an error that the operating system reported, the Session reports the error with the third element of `OSError`, in double quotes and parentheses, after [`Message`](#message), and the [display form](#display-form) of `⎕DMX` includes `OSError`. This is not the case for an event that [`⎕SIGNAL`](signal-extended.md) generates. The clean-state value of `OSError` is `0 0 ''`, and it is also `0 0 ''` for an error that the operating system did not report.

<h4 class="example">Examples</h4>

Under Unix, tying a file that does not exist gives:

```apl
      'nonexistent'⎕FTIE 0
FILE NAME ERROR: nonexistent: Unable to open file ("No such file or directory")
      'nonexistent'⎕FTIE 0
                   ∧
      ⎕DMX
 EM       FILE NAME ERROR
 Message  nonexistent: Unable to open file
 OSError  0 2  No such file or directory
```

Under Microsoft Windows, it gives:

```apl
      'nonexistent'⎕FTIE 0
FILE NAME ERROR: nonexistent: Unable to open file ("The system cannot find the file specified.")
      'nonexistent'⎕FTIE 0
                   ∧
      ⎕DMX
 EM       FILE NAME ERROR
 Message  nonexistent: Unable to open file
 OSError  1 2  The system cannot find the file specified.
```

### `Vendor`

`Vendor` is `'Dyalog'` for an error that the interpreter detected, as a character vector. For an event that [`⎕SIGNAL`](signal-extended.md) generates, it can be another value. Its clean-state value is `''`.

<h4 class="example">Example</h4>

```apl
      ⎕DMX.Vendor
Dyalog
      ⎕SIGNAL⊂('EN' 500)('Vendor' 'Acme')('Message' 'Widget not found')
ERROR 500: Widget not found
      ⎕SIGNAL⊂('EN' 500)('Vendor' 'Acme')('Message' 'Widget not found')
      ∧
      ⎕DMX.Vendor
Acme
```

## Display Form

`⎕DMX` is displayed as a character matrix with a row for [`EM`](#em) and a row for [`Message`](#message), each with the name of the member followed by its value. The display has a row for [`OSError`](#oserror) too if the interpreter detected an error that the operating system reported. Before any error, the display is empty. Dyalog Ltd might change how `⎕DMX` is displayed in a future release.

<h3 class="example">Example</h3>

```apl
      ⎕SIGNAL 0
      ⍴⎕FMT ⎕DMX
0 0
      ÷0
DOMAIN ERROR: Divide by zero
      ÷0
      ∧
      ⍴⎕FMT ⎕DMX
2 25
```

## Isolation of Handled Errors

While an error handler runs, `⎕DMX` describes the error that it handles, and when the handler ends, `⎕DMX` is restored to its earlier value. This means that code that traps errors as a matter of course, such as a utility that traps `FILE NAME ERROR` to create a missing file, does not leave irrelevant information in `⎕DMX`. An error that occurs inside a handler updates its `⎕DMX`.

|Error handler|Restored when|
|-------------|-------------|
|The `:Case`, `:CaseList`, or `:Else` clause of a [`:Trap`](../../programming-reference-guide/defined-functions-and-operators/traditional-functions-and-operators/control-structures/trap.md) control structure|`:EndTrap` is reached|
|The expression to the right of a dfn [error guard](../../programming-reference-guide/defined-functions-and-operators/dfns-and-dops/error-guards.md)|The error guard ends|
|A function that localises [`⎕TRAP`](trap.md)|The function ends, even if the trap definition that applies was set by a calling function|

A cutback trap in `⎕TRAP` cuts the stack back to the function that set it, and `⎕DMX` then keeps describing the error until that function ends.

<h3 class="example">Examples</h3>

`NewFile` creates a component file, and replaces the file if it exists:

```apl
      ∇ R←NewFile name
        :Trap 22
            R←name ⎕FCREATE 0
        :Else
            ⎕←⎕DMX
            R←name ⎕FTIE 0
            name ⎕FERASE R
            R←name ⎕FCREATE 0
        :EndTrap
        ⎕FUNTIE R
      ∇
      ⎕SIGNAL 0
      NewFile 'pete'
1
      NewFile 'pete'
 EM       FILE NAME ERROR
 Message  pete.dcf: File exists
1
      ⎕DMX.EN
0
      ⎕EN
22
```

In this example, only `⎕DMX.EN` is displayed:

```apl
      ∇ foo n;⎕TRAP
        'Start foo'⎕DMX.EN
        ⎕TRAP←(2 'E' '→err')(11 'C' '→err')
        goo n
       err:'End foo:'⎕DMX.EN
      ∇
      ∇ goo n;⎕TRAP
        ⎕TRAP←5 'E' '→err'
        ⍎n⊃'÷0' '1 2+1 2 3' '∘'
       err:'goo:'⎕DMX.EN
      ∇
```

The `DOMAIN ERROR` (`11`) in `goo` is trapped by the cutback trap in `foo`. The stack is cut back to `foo`, which branches to its label `err`, and `⎕DMX` still describes the error there:

```apl
      ⎕SIGNAL 0
      foo 1
 Start foo  0
 End foo:  11
```

The `LENGTH ERROR` (`5`) is trapped by the trap in `goo`. `⎕DMX` describes it in `goo`, and is restored when `goo` ends:

```apl
      foo 2
 Start foo  0
 goo:  5
 End foo:  0
```

The `SYNTAX ERROR` (`2`) is trapped in `goo` by the trap definition that `foo` set, and `⎕DMX` is again restored when `goo` ends:

```apl
      foo 3
 Start foo  0
 goo:  2
 End foo:  0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕DMX DMX
</div>
