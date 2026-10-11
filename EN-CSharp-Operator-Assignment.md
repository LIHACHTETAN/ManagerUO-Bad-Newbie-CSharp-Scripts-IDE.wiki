[Українська](CSharp-Operator-Assignment) · [Русский](RU-CSharp-Operator-Assignment) · [English](EN-CSharp-Operator-Assignment) · [Deutsch](DE-CSharp-Operator-Assignment) · [Français](FR-CSharp-Operator-Assignment) · [Italiano](IT-CSharp-Operator-Assignment) · [Español](ES-CSharp-Operator-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Assignment) · [日本語](JA-CSharp-Operator-Assignment) · [한국어](KO-CSharp-Operator-Assignment)

# Appropriation

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Stores the value in a variable or writable member. Composite forms apply the operation and record the result without duplicating the calculation of the left side.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Result:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value = expression / value += amount
```

## Example 1

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        int value = 10;
        value += 5; value -= 2; value *= 3; value /= 2; value %= 7;
        Console.WriteLine(value);
    }
}
```

## Example 2

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        int mask = 0b0011;
        mask |= 0b0100; mask &= 0b0111; mask ^= 0b0001;
        mask <<= 2; mask >>= 1; mask >>>= 1;
        Console.WriteLine(mask);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/assignment-operator).
