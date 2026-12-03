---
search:
  boost: 2
---

# <span>Display Format</span> `{R}←⎕DF Y`{{key}}

This function sets the display format of the namespace in which it runs. The display format is the array that represents the namespace when it is displayed, or formatted with _format_ ([`⍕`](../primitive-functions/format.md)) or [`⎕FMT`](format-monadic.md). The namespace can also be a class, an instance, a GUI object, the root (`#`), or `⎕SE`.

<h2 class="example">Example</h2>

```apl
      cfg←()
      cfg
#.[Namespace]
      cfg.⎕DF 'Settings'
      cfg
Settings
```

## Right Argument

`Y` is a simple character array of any rank, or [`⎕NULL`](null.md), which restores the default display format. Any other value signals `DOMAIN ERROR`.

## Result

The [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is the previous display format, which is `⎕NULL` if the namespace had the default display format.

<h3 class="example">Example</h3>

This continues the opening example:

```apl
      ⎕←cfg.⎕DF 'Config'
Settings
      ⎕←cfg.⎕DF ⎕NULL
Config
      cfg
#.[Namespace]
      ⎕←cfg.⎕DF 'Settings'
[Null]
```

## Formatting

_Format_ returns the display format unchanged, while `⎕FMT` returns it as a matrix. An item of a nested array that is a reference to the namespace is displayed and formatted with the display format.

<h3 class="example">Example</h3>

```apl
      cfg←()
      cfg.⎕DF 2 2 5⍴⎕A
      cfg
ABCDE
FGHIJ

KLMNO
PQRST
      ⍴⍕cfg
2 2 5
      ⍴⎕FMT cfg
5 5
      cfg.⎕DF 'Settings'
      cfg 1 2
 Settings  1 2
```

## Static Display Format

The display format is the value of `Y` when `⎕DF` runs, and does not change when the array that `Y` was taken from changes.

<h3 class="example">Example</h3>

```apl
      user←(Name:'Pete')
      user.(⎕DF Name)
      user.Name←'Bob'
      user
Pete
```

## Scope

`⎕DF` sets the display format of the namespace in which it runs only, not of the namespaces that it contains.

<h3 class="example">Examples</h3>

```apl
      'X.Y'⎕NS ''
      X.⎕DF 'This is X'
      X
This is X
      X.Y
#.X.Y
```

The root and `⎕SE` have display formats too. Here the display format of the root is the [workspace identification](wsid.md) of a clear workspace:

```apl
      )CLEAR
clear ws
      ⎕DF ⎕WSID
      #
CLEAR WS
      ⎕SE.⎕DF 'Session'
      ⎕SE
Session
```

## Classes and Instances

A class and each of its instances have separate display formats. An instance does not take the display format of its class. A constructor can set the display format of each new instance.

<h3 class="example">Example</h3>

```apl
      ⎕FIX(
          ':Class Person'
          '    ∇ Make name'
          '      :Access Public'
          '      :Implements Constructor'
          '      ⎕DF name'
          '    ∇'
          ':EndClass'
      )
      Person.⎕DF 'The Person class'
      Person
The Person class
      p←⎕NEW Person 'Pete'
      p
Pete
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕DF DF
</div>
