# 128-Bit Decimal Floating-Point Support

## Introduction

The IEEE 754 64-bit binary floating-point (FP) data type (also known as type number 645), which Dyalog uses internally to represent floating-point values, does not have sufficient precision for certain financial computations – typically those involving large currency amounts. The binary representation also causes errors to accumulate even when all values involved in a calculation are "exact" (rounded) decimal numbers, because many decimal numbers cannot be represented exactly, regardless of the precision used to hold them. To reduce this problem, Dyalog supports the 128-bit decimal data type described by IEEE 754-2008 as an alternative representation for floating-point values.

## System Variable: Floating-Point Representation

Computations using 128-bit decimal numbers require twice as much space for storage, and run more than an order of magnitude more slowly on platforms that do not provide hardware support for the type. Hardware support is available only from IBM (POWER6 processors onwards, and System z mainframes). Even with hardware support, a slowdown of a factor of 4 can be expected. For this reason, Dyalog lets you decide whether you need the higher-precision decimal representation or prefer the faster and smaller binary representation.

The system variable [`⎕FR`](../../language-reference-guide/system-functions/fr.md) (for _floating-point representation_) can be set to `645` (the default) to indicate 64-bit binary FP, or to `1287` for 128-bit decimal FP. The configuration parameter [**DEFAULT_FR**](../../windows-installation-and-configuration-guide/configuration-parameters/default-fr.md) sets the value of `⎕FR` in a clear workspace.

The value of `⎕FR` decides the type of the result of any floating-point calculation. For example, both of these expressions give `1` when entered in the Session:

```apl
      ⎕FR=⎕DR 1.234 ⍝ Type of a floating-point constant
1
      ⎕FR=⎕DR 3÷4   ⍝ Type of any floating-point result
1
```

`⎕FR` has [namespace scope](../../language-reference-guide/system-functions/system-functions-by-category.md#system-variables). Like most other system variables, it can be localised, and a localised `⎕FR` starts with its current value.

Although `⎕FR` can vary, Dyalog is not designed for it to change while an application runs, and changing it dynamically is not recommended because the effects can be unexpected. For example, the type of a constant in a line of code (in a function or class) depends on the value of `⎕FR` when the function is fixed. Similarly, a constant typed into a line in the Session is evaluated using the value of `⎕FR` before the line runs. Therefore, the first expression above can give `0` if it is in the body of a function. If the function is edited while it is suspended, and execution is resumed, the result becomes `1`. Comparisons are also affected:

```apl
      ⎕FR←1287
      x←1÷3

      ⎕FR←645
      x=1÷3
1
```

The decimal `x` has 17 more 3s than the binary `1÷3`. Within the tolerance that applies to binary floating-point numbers (type 645), the two numbers are equal. However, the reverse experiment gives `0`, because the tolerance for decimal numbers is much narrower:

```apl
      ⎕FR←645
      x←1÷3

      ⎕FR←1287
      x=1÷3
0
```

Because `⎕FR` can vary, a single workspace can contain floating-point values of both types; existing variables are not converted when `⎕FR` changes. For example, an array that has been brought into the workspace from external storage can have a different type from `⎕FR` in the current namespace. Conversion takes place only when a new floating-point array is generated as the result of a calculation. The type of a floating-point result does not depend on the types of the arrays in the expression. Only the value of `⎕FR` when the computation is performed decides it.

Structural functions generally do not change the type. For example:

```apl
      ⎕FR←1287
      x←1.1 2.2 3.3

      ⎕FR←645
      ⎕DR x
1287
      ⎕DR 2↑x
1287
```

128-bit decimal numbers not only have greater precision (roughly 34 decimal digits); they also have a significantly larger range, from `¯1E6145` to `1E6145`. Loss of precision is accepted on conversion from 1287 to 645, but the magnitude of a number can make the conversion impossible, in which case a `DOMAIN ERROR` is signalled:

```apl
      ⎕FR←1287
      x←1E1000

      ⎕FR←645
      x+0
DOMAIN ERROR: ⎕FR=645 limits arithmetic to the range +/-1.79E308 (approx)
      x+0
       ∧
```

!!! Warning "Warning"
    Complex numbers are not recommended when `⎕FR` is `1287`:

    - Any 128-bit decimal array into which a complex number is inserted or appended is converted in its entirety to complex representation, which can lose precision.
    - All comparisons use `⎕DCT` when `⎕FR` is `1287`, and its default value is in effect `0` for complex numbers.

## Conversion between Decimal and Binary

Conversion of data from binary to decimal is logically equivalent to formatting, and the reverse conversion is equivalent to evaluating input. These operations follow the rules that are used when formatting (and evaluating) numbers with [`⎕PP`](../../language-reference-guide/system-functions/pp.md) set to `17`, which guarantees that the decimal value can be converted back to the same binary bit pattern. Because the precision of decimal floating-point numbers is much higher, there is always a large number of potential decimal values that map to the same binary number. As with formatting, the shortest decimal number that maps to a particular binary value is used as its decimal representation.

Data in component files is stored without conversion, and is converted only when a computation uses it. Data that is used repeatedly by application code in which `⎕FR` is `1287` should be stored in decimal form. Even in applications that use decimal floating point everywhere, reading component files that contain arrays of type 645, or receiving data through [`⎕NA`](../../language-reference-guide/system-functions/na.md), the .NET interface, or other external sources, allows binary floating-point values to enter the system and require conversion.

## Decimal Comparison Tolerance

When `⎕FR` is `1287`, the system variable [`⎕DCT`](../../language-reference-guide/system-functions/dct.md) specifies the comparison tolerance. The default value of `⎕DCT` is `1E¯28`, and its maximum value is `2.3283064365386962890625E¯10` (`2*¯32`), which avoids tolerant comparison of 32-bit integers.

## Name Association and Floating-Point Values

`⎕NA` supports the data type `D` to represent the Densely Packed Decimal (DPD) form of 128-bit decimal numbers, as specified by the IEEE 754-2008 standard. Dyalog uses DPD, which is the format that IBM uses for hardware support, on all platforms, although Binary Integer Decimal (BID) is the format that Intel libraries use to implement decimal arithmetic in software. The performance of 128-bit DPD and BID libraries is very similar on Intel platforms. To avoid the complication of having two internal representations, Dyalog uses the hardware format.

The support libraries for writing auxiliary processors (APs) and DLLs include functions that extract the contents of a value of type `D` as a string or as a double-precision binary floating-point number, and that convert data to `D` format.

## Decimal Floats and Microsoft .NET

Microsoft .NET contains a type named `System.Decimal`, which implements decimal floating-point numbers. However, it uses a different internal format from the format defined by IEEE 754-2008.

Dyalog includes a .NET class, `Dyalog.Dec128`, that performs arithmetic on data represented in the BID format. Computations performed by the `Dyalog.Dec128` class give the same results as the same computations performed in APL. A `DCT` property sets the comparison tolerance that is used in comparisons, and by [_ceiling_ (`⌈`)](../../language-reference-guide/primitive-functions/ceiling.md) and [_floor_ (`⌊`)](../../language-reference-guide/primitive-functions/floor.md).

The `Dyalog.Dec128` class is modelled closely on the `System.Decimal` type, and provides the same methods (Add, Ceiling, Compare, CompareTo, Divide, Equals, Finalize, Floor, FromOACurrency, GetBits, GetHashCode, GetType, GetTypeCode, MemberwiseClone, Multiply, Negate, Parse, Remainder, Round, Subtract, To*, Truncate, and TryParse) and operators (Addition, Decrement, Division, Equality, Explicit, GreaterThan, GreaterThanOrEqual, Implicit, Increment, Inequality, LessThan, LessThanOrEqual, Modulus, Multiply, Subtraction, UnaryNegation, and UnaryPlus).

The .NET interface can cast floating-point numbers to or from `System.Double`, `System.Decimal`, and `Dyalog.Dec128`, and can perform the other reasonable casts, for example, to integer types. Casting a `Dyalog.Dec128` to or from a string is lossless.

Incoming .NET data types `VT_DECIMAL` (96-bit integer) and `VT_CY` (currency value represented by a 64-bit two's complement integer, scaled by 10,000) are converted to 128-bit decimal numbers (DECFs). This conversion is performed independently of the value of `⎕FR`.

To perform arithmetic on values imported in this way, set `⎕FR` to `1287`, at least for the duration of the calculations.

The .NET interface converts `System.Decimal` to DECFs but does not convert `System.Int64` to DECFs.
