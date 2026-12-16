---
search:
  boost: 2
---

# <span>Diagnostic Message</span> `R←⎕DM`{{key}}

This is a system constant that describes the most recent error with the three lines that report it.

A newer system constant, [`⎕DMX`](dmx.md), can be used instead. Its `DM` member has the same form as `⎕DM`, but each thread has its own, and it is [restored when an error handler ends](dmx.md#isolation-of-handled-errors).

<h2 class="example">Example</h2>

```apl
      ∇ R←Recip X
        R←÷X
      ∇
      Recip 0
DOMAIN ERROR: Divide by zero
Recip[1] R←÷X
           ∧
      ⎕DM
┌────────────┬─────────────┬────────────┐
│DOMAIN ERROR│Recip[1] R←÷X│           ∧│
└────────────┴─────────────┴────────────┘
```

## Result

`R` is a three-element vector of character vectors:

|Element|Contents|
|-------|--------|
|`1⊃R`|The [event message](em.md) of the error, such as `'DOMAIN ERROR'`, without the further information that the Session displays after it, which [`⎕DMX.Message`](dmx.md#message) reports|
|`2⊃R`|The statement in which the error occurred, preceded by the name of the function and the line number, or by six spaces for a statement in the Session|
|`3⊃R`|A caret (`∧`), preceded by spaces, that marks where in the statement the error occurred|

`⎕DM` reports the most recent error in any thread, including an error that is trapped. Before any error, and after [`⎕SIGNAL 0`](signal-reset.md) or [`)RESET`](../system-commands/reset.md), `R` is an empty numeric vector.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕DM DM
</div>
