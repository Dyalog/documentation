---
search:
  boost: 2
---

# <span>Execute Unix Command</span> `{R}←⎕SH Y`{{key}}

`⎕SH` executes a Unix shell or a Microsoft Windows Command Processor. `⎕SH` is a synonym of `⎕CMD`. Either function cab be used in either environment (Unix or Windows) with the same effect. `⎕SH` is probably more natural for the Unix user. This section describes the behaviour of `⎕SH` and `⎕CMD` under Unix. See [Execute Windows Command](execute-windows-command.md) for a discussion of the behaviour of these system functions under Windows.

The system commands [`)SH`](../system-commands/sh.md) and [`)CMD`](../system-commands/cmd.md) provide similar facilities.

`Y` must be a simple character scalar or vector representing a Unix shell command.  `R` is a nested vector of character vectors.

`Y` can be any acceptable Unix command. If the command does not produce any output, `R` is `0⍴⊂''` but the result is [shy](../../programming-reference-guide/introduction/results.md#shy-results). If the command has a non-zero exit code, then APL will signal a `DOMAIN ERROR`. If the command returns a result and has a zero exit code, then each element of `R` will be a line from the standard output (stdout) of the command. Output from standard error (stderr) is not captured unless redirected to stdout.

See also [`⎕SHELL`](shell.md).

<h2 class="example">Examples</h2>
```apl
      ⎕SH'ls'
FILES WS temp
 
      ⎕SH 'rm WS/TEST'
 
      ⎕SH 'grep bin /etc/passwd ; exit 0'
bin:!:2:2::/bin:
 
      ⎕SH 'apl MYWS <inputfile >out1 2>out2 &'
```

!!! Info "Information"
    This function is disabled and instead generates a `DOMAIN ERROR` if the [RIDE_SPAWNED](../../windows-installation-and-configuration-guide/configuration-parameters/ride-spawned.md) configuration parameter is non-zero. This is designed to prevent it from being invoked from a [Ride](https://dyalog.github.io/ride) session that does not support this type of user interface.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕SH SH
</div>
