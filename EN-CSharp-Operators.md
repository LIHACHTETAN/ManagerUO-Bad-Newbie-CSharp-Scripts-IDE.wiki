[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# Operators and evaluation order

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

| Group | Operators |
| --- | --- |
| Arithmetic | `+ - * / % ++ --` |
| Comparison | `== != < > <= >=` |
| Logic | `! && ||` |
| Bits | `~ & | ^ << >> >>>` |
| Assignment | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| Conditions and null | `?: ?? ?. ?[]` |
| Types and objects | `is as typeof sizeof new default` |
| Access and ranges | `. [] ^ ..` |

Integer division discards the fractional part. `&&` and `||` evaluate the second operand only when necessary. Parentheses make the order of expression explicit. `&` and `|` can also be applied to `bool`, evaluating both operands.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(2 + 3 * 4);
System.Console.WriteLine((2 + 3) * 4);
```

Result:

```text
14
20
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
int maximum = 100;
bool shouldWait = maximum > 0 && hp * 100 / maximum < 60;
string state = shouldWait ? "low" : "ready";
UO.Print(state);
```

```csharp
int flags = 0b0010;
flags |= 0b0100;
bool hasFlag = (flags & 0b0100) != 0;
UO.Print($"Mask={flags}, enabled={hasFlag}");
```

Official documentation: [Operators and Evaluation - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).

