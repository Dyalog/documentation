---
search:
  boost: 2
---

# <span>Expunge Objects</span> `{R}←⎕EX Y`{{key}}

This function disassociates names from their values, which makes the names available for other use.

<h2 class="example">Example</h2>

```apl
      Cost←100
      ⎕EX'Cost'
      ⎕NC'Cost'
0
```

## Right Argument

`Y` is the names, as a character scalar or vector containing one name, a character matrix with one name in each row, or a vector of character vectors with one name in each item. Any other value signals `DOMAIN ERROR`.

## Result

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is a Boolean vector with an element for each name in `Y`, which is `1` if the name is now available for use, whether it had a value or not. An element is `0` for a name that is not valid, a system name, or a label.

<h3 class="example">Example</h3>

`FOO` and `X` have no values, and `⎕IO` and `123` cannot be expunged:

```apl
      ⎕←⎕EX'FOO' '⎕IO' 'X' '123'
1 0 1 0
```

## Running Functions

A running or suspended function or operator whose name is expunged continues to run until it completes, but the name is available for other use immediately.

<h3 class="example">Example</h3>

[`⎕STOP`](stop.md) suspends `FOO` before its first line. After `FOO` is expunged, `FOO` names a variable, while the suspended function completes with its own result:

```apl
      ∇ R←FOO
        R←10
      ∇
      1 ⎕STOP'FOO'
      FOO

FOO[1]
      ⎕EX'FOO'
      )SI
#.FOO[1]*
      FOO←1 2 3
      →⎕LC
10
      FOO
1 2 3
```

## Local Names

Expunging a name that a running function localises removes its local value. The global value of the name is not affected.

<h3 class="example">Example</h3>

```apl
      ∇ R←Local;X
        X←'local'
        ⎕EX'X'
        R←⎕NC'X'
      ∇
      X←'global'
      Local
0
      X
global
```

## Kinds of Object

Expunging some kinds of object has further effects, as described in the following sections.

### External Variables

The external array is disassociated from the name, but its file remains.

<h4 class="example">Example</h4>

```apl
      'ext'⎕XT'V'
      V←1 2 3
      ⎕EX'V'
      'ext'⎕XT'V'
      V
1 2 3
```

### GUI Objects

The object and all its children are deleted, and removed from the screen.

<h4 class="example">Example</h4>

```apl
      'T'⎕WC'Timer'('Interval' 60000)
      'T.C'⎕WC'Timer'('Interval' 60000)
      ⎕EX'T'
      ⎕NC'T'
0
```

Under Microsoft Windows, the expression `⎕EX'.'` deletes all the GUI objects that the current thread owns in the root namespace, but not those in other namespaces. If thread `0` executes it, it also resets all the properties of the Root object to their default values. Any unprocessed events in the event queue are discarded. The result is `0`, because `'.'` itself is not expunged.

<h4 class="example">Example</h4>

```apl
      'F'⎕WC'Form' 'Root test'
      'T'⎕WC'Timer'('Interval' 60000)
      'ns'⎕NS''
      'ns.F2'⎕WC'Form' 'Namespace test'
      '.'⎕WS'Event' 1001 1
      ⎕←⎕EX'.'
0
      ⎕NC↑'F' 'T' 'ns.F2'
0 0 9
      '.'⎕WG'Event'
0 0
```

### Namespaces

The name no longer refers to the namespace. The namespace itself remains while other references to it exist.

<h4 class="example">Example</h4>

```apl
      Config←(Width:80)
      C←Config
      ⎕EX'Config'
      C.Width
80
```

### Triggers

If the name is a [trigger](../../programming-reference-guide/triggers/triggers.md), it is disconnected from the trigger function, which is not called when the name is assigned again. Fixing the trigger function again connects the name to it again.

<h4 class="example">Example</h4>

```apl
      ∇ Trig args
        :Implements Trigger X
        ⎕←'triggered'
      ∇
      X←1
triggered
      ⎕EX'X'
      X←2
      ⎕FX ⎕NR'Trig'
      X←3
triggered
```

### Other Objects

- A shared variable is retracted, as [`⎕SVR`](svr.md) does.
- If the name is the last remaining external function of an auxiliary process, the auxiliary process is terminated.
- If the name is the last reference into a dynamic link library, the library is freed.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕EX EX
</div>
