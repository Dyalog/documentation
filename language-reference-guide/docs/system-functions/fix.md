---
search:
  boost: 2
---

# <span>Define</span> `{R}←{X}⎕FIX Y`{{key}}

This function defines namespaces, classes, interfaces, and functions from their source code, or script.

<h2 class="example">Example</h2>

```apl
      ⎕FIX ':Namespace Stats' 'Mean←{(+/⍵)÷≢⍵}' ':EndNamespace'
      Stats.Mean 1 2 3 4
2.5
```

## Right Argument

`Y` is the script, as a vector with one line in each item, where each item is a character vector or scalar.

Alternatively, `Y` is a character vector that is `file://` followed by the name of a file that contains the script. The name can be absolute or relative to the current directory. Under Microsoft Windows, both `/` and `\` separate directories; `/` works on all platforms. `⎕FIX` records the file of each object that it defines from a file, which [`5177⌶`](../primitive-operators/i-beam/list-loaded-file-objects.md) lists.

<h3 class="example">Example</h3>

```apl
      (⊂':Namespace Greet' 'Hello←{''Hello, '',⍵}' ':EndNamespace')⎕NPUT 'greet.apln'
      ⎕FIX 'file://greet.apln'
      Greet.Hello 'World'
Hello, World
```

## Left Argument

`X` specifies what the script can define:

|`X`|Script|Effect|
|:---:|---|---|
|`0`|One namespace, class, or interface, named or not|The object exists only while a reference to it exists|
|`1`<br><small>(default)</small>|One namespace, class, or interface, named or not|A named object is defined in the current namespace|
|`2`|Any number of named namespaces, classes, interfaces, and functions|The objects are defined in the current namespace|

## Result

If `X` is `0` or `1`, the [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is a reference to the namespace, class, or interface. For an unnamed script, `R` is the only reference to it.

<h3 class="example">Example</h3>

`⎕FIX` defines the named class `MyClass`, and `MyRef` is a reference to it:

```apl
      MyRef←⎕FIX ':Class MyClass' ':EndClass'
      ⎕NC 'MyClass' 'MyRef'
9.4 9.4
      MyRef≡MyClass
1
```

With `X` set to `0`, `MyClass2` is not defined, and `MyRef2` is the only way to reach the class:

```apl
      MyRef2←0 ⎕FIX ':Class MyClass2' ':EndClass'
      ⎕NC 'MyClass2' 'MyRef2'
0 9.4
      MyRef2
#.MyClass2
```

An unnamed class is reached through the result:

```apl
      Person←⎕FIX(
          ':Class'
          '    ∇ Make name'
          '      :Access Public'
          '      :Implements Constructor'
          '      ⎕DF name'
          '    ∇'
          ':EndClass'
      )
      ⎕NEW Person 'Pete'
Pete
```

If `X` is `2`, the shy result `R` is a vector of the names of the objects that `⎕FIX` defines, in no particular order.

## Several Objects

If `X` is `2`, the script can contain any number of namespaces, classes, interfaces, and functions, which must all be named:

- if the script contains more than one object, the header line of each traditional function must start with `∇`, and the function must end with a line that is `∇`
- a derived function, or a function defined by assignment, can only be in a namespace or class

`2 ⎕FIX` is not atomic. When it signals an error, objects that precede the error in the script can already be defined.

<h3 class="example">Example</h3>

```apl
      ⎕←2 ⎕FIX(
          ':Namespace Stats'
          '    Mean←{(+/⍵)÷≢⍵}'
          ':EndNamespace'
          '∇ R←Twice X'
          '  R←2×X'
          '∇'
          'Half←{⍵÷2}'
      )
 Half  Twice  Stats
```

## Dfns in Scripts

A multi-line dfn or dop must start on a line of its own. If a `⋄` precedes it on its first line, the script has errors.

A dfn or dop in `Y` does not fix if any parenthesis or bracket in it is unmatched, because [array notation](../../programming-reference-guide/introduction/arrays/array-notation.md#defined-functions) lets a parenthesis or bracket span several lines.

<h3 class="example">Example</h3>

```apl
      ⎕FIX ':Namespace Calc' 'a←1' 'Inc←{' '⍵+a' '}' ':EndNamespace'
      Calc.Inc 1
2
```

## Variant Options

`⎕FIX` supports four variant options, `Quiet`, `FixWithErrors`, `AllowLateBinding`, and `InjectReferences`, specified using the _variant_ operator [`⍠`](../primitive-operators/variant.md), summarised in [](#variantoptionsforfix), and described in detail beneath it. There is no principal option.

Table: Variant options for `⎕FIX` { #variantoptionsforfix }

|Variant Option|Value|Effect|
|---|:---:|---|
|[`Quiet`](#variant-option-quiet)|`0`<br><small>(default)</small>|Errors in the script are reported|
|_-  -_|`1`|Errors in the script are not reported|
|[`FixWithErrors`](#variant-option-fixwitherrors)|`0`|A script with errors signals `DOMAIN ERROR`|
||`1`<br><small>(default)</small>|The objects are defined despite errors|
|_-  -_|`2`|The user chooses whether to define the objects|
|[`AllowLateBinding`](#variant-option-allowlatebinding)|`0`|A class whose base class is not defined is an error|
|_-  -_|`1`<br><small>(default)</small>|A class whose base class is not defined is fixed|
|[`InjectReferences`](#variant-option-injectreferences)|`'All'`|Lexical scope applies to all the objects|
||`'InClasses'`<br><small>(default)</small>|Lexical scope applies to classes|
|_-  -_|`'None'`|Lexical scope does not apply|

### Variant Option: `Quiet`

The `Quiet` variant option (a Boolean) specifies whether `⎕FIX` reports the errors in the script. The default is `0`.

If `Quiet` is `0`, `⎕FIX` reports each error, with its line and column, in the Status window, or in the Session window if there is no Status window, as in the terminal (tty) interface.

<h4 class="example">Example</h4>

The undefined name `x` is an error, which is not reported. `⎕FIX` defines `Calc` anyway, because [`FixWithErrors`](#variant-option-fixwitherrors) is `1`:

```apl
      (⎕FIX⍠'Quiet' 1)':Namespace Calc' 'Inc←{⍵+1}' 'x' ':EndNamespace'
      Calc.Inc 1
2
```

### Variant Option: `FixWithErrors`

The `FixWithErrors` variant option specifies what `⎕FIX` does with a script that has errors:

- `0` – signals `DOMAIN ERROR`. If `X` is `2`, objects that precede the error in the script can already be defined.
- `1` – defines the objects in the script despite their errors. An object that cannot be defined at all, such as a function with the name of a variable, is left out, and its name is not in the result.
- `2` – displays a message box, in which the user chooses whether to define the objects. Where there is no message box, as in the terminal (tty) interface, `2` has the same effect as `0`.

The default is `1`.

<h4 class="example">Example</h4>

`Beta` has an error, but `Alpha` precedes it, and is defined:

```apl
      src←(
          ':Namespace Alpha'
          ':EndNamespace'
          ':Namespace Beta'
          '    x'
          ':EndNamespace'
      )
      2(⎕FIX⍠('Quiet' 1)('FixWithErrors' 0))src
DOMAIN ERROR: There were errors processing the script
      2(⎕FIX⍠('Quiet' 1)('FixWithErrors' 0))src
       ∧
      ⎕NC 'Alpha' 'Beta'
9.1 0
```

### Variant Option: `AllowLateBinding`

The `AllowLateBinding` variant option (a Boolean) specifies whether a class can have a base class that is neither in the script nor defined in the workspace. The default is `1`.

If `AllowLateBinding` is `1`, `⎕FIX` defines such a class, but [`⎕NEW`](new.md) cannot create an instance of it until the base class is defined. If `AllowLateBinding` is `0`, the missing base class is an error in the script, and [`FixWithErrors`](#variant-option-fixwitherrors) determines whether `⎕FIX` defines the class.

<h4 class="example">Example</h4>

```apl
      ⎕FIX ':Class Dog: Animal' ':EndClass'
      ⎕NEW Dog
DOMAIN ERROR: Base class for Class "Dog" has not been resolved
      ⎕NEW Dog
      ∧
      ⎕FIX ':Class Animal' ':EndClass'
      ⎕NEW Dog
#.[Dog]
```

### Variant Option: `InjectReferences`

The `InjectReferences` variant option specifies where `⎕FIX` inserts internal references, which implement [lexical scope](../../earlier-release-notes/release-notes-v19-0/introduction/lexical-scope-in-scripts.md) in the script:

- `'All'` – into all the objects in the script
- `'InClasses'` – into the classes in the script, but not into namespaces
- `'None'` – nowhere, and lexical scope does not apply

The default is `'InClasses'`.

The examples in this section map this family tree onto classes and namespaces:

![family tree for fix](../img/family-tree-for-fix.png)

Female family members are classes, and male family members are namespaces. `Pete` is a namespace:

```apl
      :Namespace Pete
          :Namespace Andy
              :Class Aisha
              :Access Public
              :EndClass
          :EndNamespace

          :Class Katherine
          :Access Public
              :Namespace Woody
              :EndNamespace
              :Namespace George
              :EndNamespace
          :EndClass
      :EndNamespace
```

`Jill` is a class:

```apl
      :Class Jill
      :Access Public
          :Namespace Andy
              :Class Aisha
              :Access Public
              :EndClass
          :EndNamespace

          :Class Katherine
          :Access Public
              :Namespace Woody
              :EndNamespace
              :Namespace George
              :EndNamespace
          :EndClass
      :EndClass
```

<h4 class="example">Example</h4>

`Pete` is fixed again with `InjectReferences` set to `'All'`:

```apl
      2(⎕FIX⍠'InjectReferences' 'All')⎕SRC Pete
```

Now code in `Pete` can refer to `Aisha`, `Andy`, `George`, `Katherine`, and `Woody`, and code in `Andy` can refer to `Aisha` and `Katherine`. With `InjectReferences` set to `'InClasses'`:

```apl
      2(⎕FIX⍠'InjectReferences' 'InClasses')⎕SRC Pete
```

Code in `Pete` can refer only to `Andy` and `Katherine`, and code in `Andy` can refer only to `Aisha`.

For each value of `InjectReferences`, a table shows which objects the code in each object of `Pete` can refer to. Each row is the object that contains the code:

|'All'    |Pete  |Andy  |Aisha |Katherine|Woody |George|
|---------|------|------|------|---------|------|------|
|Pete     |&nbsp;|✔     |✔     |✔        |✔     |✔     |
|Andy     |&nbsp;|&nbsp;|✔     |✔        |&nbsp;|&nbsp;|
|Aisha    |✔     |✔     |✔     |&nbsp;   |&nbsp;|&nbsp;|
|Katherine|✔     |✔     |&nbsp;|✔        |✔     |✔     |
|Woody    |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|✔     |
|George   |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |✔     |&nbsp;|

|'InClasses'|Pete  |Andy  |Aisha |Katherine|Woody |George|
|-----------|------|------|------|---------|------|------|
|Pete       |&nbsp;|✔     |&nbsp;|✔        |&nbsp;|&nbsp;|
|Andy       |&nbsp;|&nbsp;|✔     |&nbsp;   |&nbsp;|&nbsp;|
|Aisha      |✔     |✔     |✔     |&nbsp;   |&nbsp;|&nbsp;|
|Katherine  |✔     |✔     |&nbsp;|✔        |✔     |✔     |
|Woody      |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|George     |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|

|'None'   |Pete  |Andy  |Aisha |Katherine|Woody |George|
|---------|------|------|------|---------|------|------|
|Pete     |&nbsp;|✔     |&nbsp;|✔        |&nbsp;|&nbsp;|
|Andy     |&nbsp;|&nbsp;|✔     |&nbsp;   |&nbsp;|&nbsp;|
|Aisha    |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|Katherine|&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|Woody    |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|George   |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|

These tables show the same for `Jill`:

|'All'    |Jill  |Andy  |Aisha |Katherine|Woody |George|
|---------|------|------|------|---------|------|------|
|Jill     |✔     |✔     |✔     |✔        |✔     |✔     |
|Andy     |&nbsp;|&nbsp;|✔     |✔        |&nbsp;|&nbsp;|
|Aisha    |✔     |✔     |✔     |&nbsp;   |&nbsp;|&nbsp;|
|Katherine|✔     |✔     |&nbsp;|✔        |✔     |✔     |
|Woody    |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|✔     |
|George   |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |✔     |&nbsp;|

|'InClasses'|Jill  |Andy  |Aisha |Katherine|Woody |George|
|-----------|------|------|------|---------|------|------|
|Jill       |✔     |✔     |✔     |✔        |✔     |✔     |
|Andy       |&nbsp;|&nbsp;|✔     |&nbsp;   |&nbsp;|&nbsp;|
|Aisha      |✔     |✔     |✔     |&nbsp;   |&nbsp;|&nbsp;|
|Katherine  |✔     |✔     |&nbsp;|✔        |✔     |✔     |
|Woody      |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|George     |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|

|'None'   |Jill  |Andy  |Aisha |Katherine|Woody |George|
|---------|------|------|------|---------|------|------|
|Jill     |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|Andy     |&nbsp;|&nbsp;|✔     |&nbsp;   |&nbsp;|&nbsp;|
|Aisha    |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|Katherine|&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|Woody    |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|
|George   |&nbsp;|&nbsp;|&nbsp;|&nbsp;   |&nbsp;|&nbsp;|

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FIX FIX
</div>
