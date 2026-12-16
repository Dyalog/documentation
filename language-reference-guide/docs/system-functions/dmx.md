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

The members of `⎕DMX` are properties (name class `2.6`), and assigning to one of them signals `DOMAIN ERROR`. `⎕DMX` itself cannot be assigned or localised. Dyalog Ltd might add members in a future release, and change how `⎕DMX` is displayed.

|Name|Value|
|----|-----|
|`Category`|The category of the error, as a character vector, such as `'General'` or `'Component file system'`|
|`DM`|The three lines that report the error, as [`⎕DM`](dm.md) gives them|
|`EM`|The [event message](em.md) for `EN`, as a character vector|
|`EN`|The event number, as an integer, as [`⎕EN`](en.md) gives it|
|`ENX`|The sub-error number, as an integer, which identifies `Message` within `Category`|
|`HelpURL`|The address of a web page that describes the error, as a character vector|
|`InternalLocation`|The file name and line number of the interpreter source code that detected the error, as a two-item vector, which can help Dyalog Ltd to investigate an issue|
|`Message`|Further information about the error, as a character vector, which the Session displays after the event message|
|`OSError`|The error that the operating system or a child process reported, if any, as a three-item vector described under [Operating System Errors](#operating-system-errors)|
|`Vendor`|`'Dyalog'` for an error that the interpreter detected, as a character vector. [`⎕SIGNAL`](signal-extended.md) can set another value|

Before any error, and after [`⎕SIGNAL 0`](signal-reset.md) or [`)RESET`](../system-commands/reset.md), `EN` and `ENX` are `0`, `OSError` is `0 0 ''`, and the other members are empty.

<h3 class="example">Example</h3>

This continues the opening example:

```apl
      ⎕DMX.(EN ENX Category)
┌──┬─┬───────┐
│11│1│General│
└──┴─┴───────┘
      ⎕DMX.HelpURL
https://docs.dyalog.com/dmx/21.0/General/1
```

### Operating System Errors

`OSError` is a three-item vector:

|Item|Contents|
|----|--------|
|`1⊃⎕DMX.OSError`|How the error was obtained: `0` – from the C library's `errno`, `1` – from the Microsoft Windows `GetLastError()` function, or `2` – as the exit status of a child process|
|`2⊃⎕DMX.OSError`|The error number|
|`3⊃⎕DMX.OSError`|The description of the error that the operating system gives, as a character vector|

If no such error was reported, `OSError` is `0 0 ''`, and the display of `⎕DMX` omits it.

<h4 class="example">Example</h4>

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

## Thread Scope

Each thread has its own `⎕DMX`, which describes the most recent error in that thread. By contrast, `⎕DM` and `⎕EN` report the most recent error in any thread.

## Isolation of Handled Errors

While an error handler runs, `⎕DMX` describes the error that it handles, and when the handler ends, `⎕DMX` is restored to its earlier value. This means that code that traps errors as a matter of course, such as a utility that traps `FILE NAME ERROR` to create a missing file, does not leave irrelevant information in `⎕DMX`. An error that occurs inside a handler updates its `⎕DMX`.

|Error handler|Restored when|
|-------------|-------------|
|The `:Case`, `:CaseList`, or `:Else` clause of a [`:Trap`](../../programming-reference-guide/defined-functions-and-operators/traditional-functions-and-operators/control-structures/trap.md) control structure|`:EndTrap` is reached|
|The expression to the right of a dfn error guard|The error guard ends|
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
