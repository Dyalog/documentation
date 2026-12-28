---
search:
  boost: 2
---

# <span>Define from Script</span> `{R}←{X}⎕FIX Y`{{key}}

This function defines namespaces, classes, interfaces, and functions from their source code, or script.

<h2 class="example">Example</h2>

```apl
      ⎕FIX(
          ':Namespace Stats'
          '    Mean←{(+/⍵)÷≢⍵}'
          ':EndNamespace'
      )
      Stats.Mean 1 2 3 4
2.5
```

## Right Argument

`Y` is the script, as a vector with one line in each item, where each item is a character vector or scalar.

Alternatively, `Y` is a character vector that is the name of a file that contains the script, optionally prefixed with `file://`. The name can be absolute or relative to the current directory. Under Microsoft Windows, both `/` and `\` separate directories; `/` works on all platforms. `⎕FIX` records the file of each object that it defines from a file, which [`5177⌶`](../primitive-operators/i-beam/list-loaded-file-objects.md) lists.

<h3 class="example">Example</h3>

```apl
      src←(
          ':Namespace Greet'
          '    Hello←{''Hello, '',⍵}'
          ':EndNamespace'
      )
      (⊂src)⎕NPUT 'greet.apln'
      ⎕FIX 'greet.apln'
      Greet.Hello 'World'
Hello, World
```

## Left Argument

`X` specifies what the script can define:

|`X`|Script|Effect|
|:---:|---|---|
|`0`|One namespace, class, or interface, named or not|The name of a named object is not assigned|
|`1`<br><small>(default)</small>|One namespace, class, or interface, named or not|A named object is assigned to its name in the current namespace|
|`2`|Any number of named namespaces, classes, interfaces, and functions|Each object is assigned to its name in the current namespace|

## Result

If `X` is `0` or `1`, the [shy](../../programming-reference-guide/introduction/results.md#shy-results) result `R` is a reference to the namespace, class, or interface. If the script is unnamed, or `X` is `0`, `R` is the only reference to it, and the object exists only while a reference to it exists.

<h3 class="example">Example</h3>

`⎕FIX` defines the named class `MyClass`, and `MyRef` is a reference to it:

```apl
      MyRef←⎕FIX ':Class MyClass' ':EndClass'
      42 ⎕ATX 'MyClass' 'MyRef'
9.4 9.4
      MyRef≡MyClass
1
```

With `X` set to `0`, the class is named `MyClass2`, but the name `MyClass2` is not assigned in the current namespace. `MyRef2` is the only reference to the class, although code inside the class can still refer to it as `MyClass2`:

```apl
      MyRef2←0 ⎕FIX(
          ':Class MyClass2'
          '    ∇ R←Self'
          '      :Access Public Shared'
          '      R←MyClass2'
          '    ∇'
          ':EndClass'
      )
      42 ⎕ATX 'MyClass2' 'MyRef2'
0 9.4
      MyRef2.Self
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
      ⎕FIX(
          ':Namespace Calc'
          '    a←1'
          '    Inc←{'
          '        ⍵+a'
          '    }'
          ':EndNamespace'
      )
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
      (⎕FIX⍠'Quiet' 1)(
          ':Namespace Calc'
          '    Inc←{⍵+1}'
          '    x'
          ':EndNamespace'
      )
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
      42 ⎕ATX 'Alpha' 'Beta'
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

The examples in this section use this family tree of objects. The names of classes begin with a vowel and are white in the diagrams, and the names of namespaces begin with a consonant and are black. The top object is the namespace `Sam` in one script, and the class `Alex` in the other, as [](#fix-inject-tree) shows.

Figure: Family tree of the objects in the examples { #fix-inject-tree }

![Sam or Alex contains Robin and Oakley; Robin contains Eden; Oakley contains Drew and Kim](../img/fix-inject-tree.svg)

In each table, a row shows the objects that the code in one object can refer to. Each table is followed by a diagram of the same references ([](#fix-inject-namespace-all) to [](#fix-inject-class-none)). In each diagram, an arrow points from an object to each object whose code can refer to it, as an assignment arrow points from a value to the name that receives it. The arrows that point to an object have the colour of that object.

#### Namespace at the Top

`Sam` is a namespace:

```apl
      :Namespace Sam
          :Namespace Robin
              :Class Eden
              :Access Public
              :EndClass
          :EndNamespace

          :Class Oakley
          :Access Public
              :Namespace Drew
              :EndNamespace
              :Namespace Kim
              :EndNamespace
          :EndClass
      :EndNamespace
```

<h5 class="example">Example</h5>

`Sam` is fixed again from its script with `InjectReferences` set to `'All'`:

```apl
      2(⎕FIX⍠'InjectReferences' 'All')62 ⎕ATX 'Sam'
```

Now code in `Sam` can refer to `Robin`, `Eden`, `Oakley`, `Drew`, and `Kim`, and code in `Robin` can refer to `Eden` and `Oakley`. With `InjectReferences` set to `'InClasses'`:

```apl
      2(⎕FIX⍠'InjectReferences' 'InClasses')62 ⎕ATX 'Sam'
```

Code in `Sam` can refer only to `Robin` and `Oakley`, and code in `Robin` can refer only to `Eden`.

<style id="inject-tables">
/* The InjectReferences tables are the last on the page: the first
   column fits its names, and each other column fits seven characters */
.md-typeset #inject-tables ~ div table th {
  min-width: 0;
}
.md-typeset #inject-tables ~ div table th:not(:first-child) code {
  display: inline-block;
  width: 7ch;
}
</style>

|`'All'`|`←Sam`|`←Robin`|`←Eden`|`←Oakley`|`←Drew`|`←Kim`|
|---|:---:|:---:|:---:|:---:|:---:|:---:|
|`Sam`|&nbsp;|✔|✔|✔|✔|✔|
|`Robin`|&nbsp;|&nbsp;|✔|✔|&nbsp;|&nbsp;|
|`Eden`|✔|✔|✔|&nbsp;|&nbsp;|&nbsp;|
|`Oakley`|✔|✔|&nbsp;|✔|✔|✔|
|`Drew`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|✔|
|`Kim`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|✔|&nbsp;|

Figure: References with `InjectReferences` set to `'All'` and the namespace `Sam` at the top { #fix-inject-namespace-all }

![Diagram of the references in the preceding table](../img/fix-inject-namespace-all.svg)

|`'InClasses'`|`←Sam`|`←Robin`|`←Eden`|`←Oakley`|`←Drew`|`←Kim`|
|---|:---:|:---:|:---:|:---:|:---:|:---:|
|`Sam`|&nbsp;|✔|&nbsp;|✔|&nbsp;|&nbsp;|
|`Robin`|&nbsp;|&nbsp;|✔|&nbsp;|&nbsp;|&nbsp;|
|`Eden`|✔|✔|✔|&nbsp;|&nbsp;|&nbsp;|
|`Oakley`|✔|✔|&nbsp;|✔|✔|✔|
|`Drew`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|
|`Kim`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|

Figure: References with `InjectReferences` set to `'InClasses'` and the namespace `Sam` at the top { #fix-inject-namespace-inclasses }

![Diagram of the references in the preceding table](../img/fix-inject-namespace-inclasses.svg)

|`'None'`|`←Sam`|`←Robin`|`←Eden`|`←Oakley`|`←Drew`|`←Kim`|
|---|:---:|:---:|:---:|:---:|:---:|:---:|
|`Sam`|&nbsp;|✔|&nbsp;|✔|&nbsp;|&nbsp;|
|`Robin`|&nbsp;|&nbsp;|✔|&nbsp;|&nbsp;|&nbsp;|
|`Eden`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|
|`Oakley`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|✔|✔|
|`Drew`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|
|`Kim`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|

Figure: References with `InjectReferences` set to `'None'` and the namespace `Sam` at the top { #fix-inject-namespace-none }

![Diagram of the references in the preceding table](../img/fix-inject-namespace-none.svg)

#### Class at the Top

`Alex` is a class:

```apl
      :Class Alex
      :Access Public
          :Namespace Robin
              :Class Eden
              :Access Public
              :EndClass
          :EndNamespace

          :Class Oakley
          :Access Public
              :Namespace Drew
              :EndNamespace
              :Namespace Kim
              :EndNamespace
          :EndClass
      :EndClass
```

`Alex` is fixed again from its script with each value of `InjectReferences`, as `Sam` is:

|`'All'`|`←Alex`|`←Robin`|`←Eden`|`←Oakley`|`←Drew`|`←Kim`|
|---|:---:|:---:|:---:|:---:|:---:|:---:|
|`Alex`|✔|✔|✔|✔|✔|✔|
|`Robin`|&nbsp;|&nbsp;|✔|✔|&nbsp;|&nbsp;|
|`Eden`|✔|✔|✔|&nbsp;|&nbsp;|&nbsp;|
|`Oakley`|✔|✔|✔|✔|✔|✔|
|`Drew`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|✔|
|`Kim`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|✔|&nbsp;|

Figure: References with `InjectReferences` set to `'All'` and the class `Alex` at the top { #fix-inject-class-all }

![Diagram of the references in the preceding table](../img/fix-inject-class-all.svg)

|`'InClasses'`|`←Alex`|`←Robin`|`←Eden`|`←Oakley`|`←Drew`|`←Kim`|
|---|:---:|:---:|:---:|:---:|:---:|:---:|
|`Alex`|✔|✔|✔|✔|✔|✔|
|`Robin`|&nbsp;|&nbsp;|✔|&nbsp;|&nbsp;|&nbsp;|
|`Eden`|✔|✔|✔|&nbsp;|&nbsp;|&nbsp;|
|`Oakley`|✔|✔|✔|✔|✔|✔|
|`Drew`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|
|`Kim`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|

Figure: References with `InjectReferences` set to `'InClasses'` and the class `Alex` at the top { #fix-inject-class-inclasses }

![Diagram of the references in the preceding table](../img/fix-inject-class-inclasses.svg)

|`'None'`|`←Alex`|`←Robin`|`←Eden`|`←Oakley`|`←Drew`|`←Kim`|
|---|:---:|:---:|:---:|:---:|:---:|:---:|
|`Alex`|&nbsp;|✔|&nbsp;|✔|&nbsp;|&nbsp;|
|`Robin`|&nbsp;|&nbsp;|✔|&nbsp;|&nbsp;|&nbsp;|
|`Eden`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|
|`Oakley`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|✔|✔|
|`Drew`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|
|`Kim`|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|&nbsp;|

Figure: References with `InjectReferences` set to `'None'` and the class `Alex` at the top { #fix-inject-class-none }

![Diagram of the references in the preceding table](../img/fix-inject-class-none.svg)

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FIX FIX
</div>
