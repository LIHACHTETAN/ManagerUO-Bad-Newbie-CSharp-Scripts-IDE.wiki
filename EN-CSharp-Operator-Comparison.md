[Українська](CSharp-Operator-Comparison) · [Русский](RU-CSharp-Operator-Comparison) · [English](EN-CSharp-Operator-Comparison) · [Deutsch](DE-CSharp-Operator-Comparison) · [Français](FR-CSharp-Operator-Comparison) · [Italiano](IT-CSharp-Operator-Comparison) · [Español](ES-CSharp-Operator-Comparison) · [繁體中文](ZH-TW-CSharp-Operator-Comparison) · [日本語](JA-CSharp-Operator-Comparison) · [한국어](KO-CSharp-Operator-Comparison)

# Comparison

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Compares the order of numeric values ​​and returns bool. Operators can be declared for user types.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine(count > 2);
```

Result:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
left < right / left >= right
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
        int value = 12;
        Console.WriteLine($"{value < 15}:{value > 5}:{value <= 12}:{value >= 12}");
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
        decimal balance = 12.5M, price = 8M;
        Console.WriteLine(balance >= price ? "Enough" : "Missing");
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/comparison-operators).
