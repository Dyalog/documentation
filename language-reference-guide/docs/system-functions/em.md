---
search:
  boost: 2
---

# <span>Event Messages</span> `R←⎕EM Y`{{key}}

This function returns the event messages for event numbers.

<h2 class="example">Examples</h2>

```apl
      ⎕EM 11
DOMAIN ERROR
      ⎕EM 11 5 2
┌────────────┬────────────┬────────────┐
│DOMAIN ERROR│LENGTH ERROR│SYNTAX ERROR│
└────────────┴────────────┴────────────┘
```

## Right Argument

`Y` is an event number, or a vector of event numbers, from `0` to `32767`. The event numbers are listed under [`⎕TRAP`](trap.md). Any other value signals `DOMAIN ERROR`, and an array of higher rank signals `RANK ERROR`.

## Result

If `Y` is a scalar, `R` is the event message for it, as a character vector. If `Y` is a vector, `R` is a vector of the event messages for its items.

An event number that has no message of its own gives the message `ERROR n`, where `n` is the number. The messages for events `1001` (a stop vector) and `1002` (a weak interrupt) are empty. The messages for errors are described under [APL Error Messages](../../programming-reference-guide/error-messages/apl-errors.md).

<h3 class="example">Example</h3>

```apl
      ⎕EM 500
ERROR 500
```

!!! Hint "Hints and Recommendations"
    To find the event number for an event message, look the message up in the messages of all the event numbers:

    ```apl
          EventNumber←(⎕EM⍳1010)⍳⊆
          EventNumber 'DOMAIN ERROR'
    11
          EventNumber 'LENGTH ERROR' 'SYNTAX ERROR'
    5 2
    ```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕EM EM
</div>
