---
search:
  boost: 2
---

# <span>Component File Hold</span> `{R}←{X}⎕FHOLD Y`{{key}}

This function holds component files and external variables, so that processes that hold a file before they update it make their updates one at a time. `⎕FHOLD` requires [access code](../../programming-reference-guide/component-files/component-files.md#permission-code) 2048 for each component file.

!!! Info "Information"
    External variables have been deprecated, and are scheduled for removal in a future release. Dyalog Ltd recommends using [`⎕MAP`](map.md) or [component files](../../programming-reference-guide/introduction/component-files.md) instead. Support for external variables is enabled by default. Setting the [`DYALOG_EXTVAR_SUPPORTED`](../../windows-installation-and-configuration-guide/configuration-parameters/dyalog-extvar-supported.md) configuration parameter to `0` disables it, and `⎕XT` then signals `SYNTAX ERROR`. The [Release Notes](../../release-notes/announcements/deprecated-functionality.md) describe how to find uses of external variables in existing code.

Each call first releases all the holds that the process has, including those on files and variables that `Y` does not name. `⎕FHOLD` then waits until no other process holds any of the files and variables that `Y` names, and holds them all.

A hold makes only other calls to `⎕FHOLD` wait, and does not stop another process from reading or writing a held file. This means that a hold protects updates only between processes that all call `⎕FHOLD` first.

<h2 class="example">Example</h2>

If every process changes the balance in component 1 with this function, each read and replace is one update:

```apl
      'accounts' ⎕FCREATE 1
      100 ⎕FAPPEND 1
      ∇ Deposit amount
        ⎕FHOLD 1
        ((⎕FREAD 1 1)+amount) ⎕FREPLACE 1 1
      ∇
      Deposit 50
      ⎕FREAD 1 1
150
```

## Left Argument

`X` is a non-negative integer time-out in milliseconds, or `¯1` for no time-out, which is the default. If `⎕FHOLD` cannot hold all the files and variables within that time, it signals `TIMEOUT` and holds none of them. With a time-out of `0`, it does not wait.

`TIMEOUT` has event number 1006, which a trap with event number `0` does not include. To trap it with [`:Trap`](../../programming-reference-guide/defined-functions-and-operators/traditional-functions-and-operators/control-structures/trap.md) or [`⎕TRAP`](trap.md), use `1006`, or `1000` for all events from 1001 to 1008.

<h3 class="example">Example</h3>

This function makes the deposit only if no other process holds the file:

```apl
      ∇ ok←TryDeposit amount
        :Trap 1006
            0 ⎕FHOLD 1
            ((⎕FREAD 1 1)+amount) ⎕FREPLACE 1 1
            ok←1
        :Else
            ok←0
        :EndTrap
      ∇
      TryDeposit 25
1
      ⎕FREAD 1 1
175
```

## Right Argument

`Y` names the component files and external variables to hold:

|`Y`|Holds|
|---|-----|
|An integer scalar or vector, or a matrix with one row|The component files with these [tie numbers](../../programming-reference-guide/component-files/component-files.md#tie-numbers)|
|A two-row integer matrix|The component files with the tie numbers in `Y[1;]`, which were tied with the [passnumbers](../../programming-reference-guide/component-files/component-files.md#file-access-control) in `Y[2;]`|
|A character scalar or simple character vector|The [external variables](xt.md) whose one-character names are the characters of `Y`|
|An enclosed character vector, or a vector of character vectors|The external variables with these names|
|A vector of integer scalars and character scalars or vectors|The component files and external variables that its items name|
|An empty array|Nothing, so that `⎕FHOLD` only releases holds|

Only the two-row form can give passnumbers, which a file tied with a passnumber needs. For example, `⎕FHOLD 5 42` holds the files with tie numbers `5` and `42`, not the file with tie number `5` and passnumber `42`.

The names in `Y` are those of external variables, not those of their files. A hold on an external variable holds its file. This means that a process that has associated another name with the same file waits too.

If a tie number is not in use, or a name is not that of an external variable, `FILE TIE ERROR` is signalled.

## Result

`R` is the [shy](../../programming-reference-guide/introduction/results.md#shy-results) value `Y[1;]` if `Y` is a matrix, and `Y` otherwise.

## Releasing Holds

A hold lasts until one of these happens:

- The process calls `⎕FHOLD` again, which first releases all its holds. `⎕FHOLD ⍬` releases them all.
- The file is [untied](funtie.md). Holds on other files remain.
- Execution returns to immediate execution, including when an untrapped error or an interrupt suspends a function. A hold made in immediate execution is therefore released at once.
- The process asks for [evaluated input](evaluated-input-output.md) with `⎕`.
- The APL session ends.

A trapped error, and a request for [character input](character-input-output.md) with `⍞`, do not release holds.

## Holds and Threads

Holds belong to the process, not to a thread. A `⎕FHOLD` in one thread does not wait for a file that another thread of the same process holds. Instead, it releases that thread's holds and makes its own. To synchronise threads, use [`:Hold`](../../programming-reference-guide/defined-functions-and-operators/traditional-functions-and-operators/control-structures/hold.md). In an application whose processes each run several threads, `⎕FHOLD` synchronises the processes and `:Hold` synchronises the threads within each process.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FHOLD FHOLD
</div>
