[Українська](CSharp-Keyword-double) · [Русский](RU-CSharp-Keyword-double) · [English](EN-CSharp-Keyword-double) · [Deutsch](DE-CSharp-Keyword-double) · [Français](FR-CSharp-Keyword-double) · [Italiano](IT-CSharp-Keyword-double) · [Español](ES-CSharp-Keyword-double) · [繁體中文](ZH-TW-CSharp-Keyword-double) · [日本語](JA-CSharp-Keyword-double) · [한국어](KO-CSharp-Keyword-double)

# C#: `double`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

64-bit floating-point binary number; approximate arithmetic.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double amount = 12.5D;
var result = amount + 2;
System.Console.WriteLine(result.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

Result:

```text
14.5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
double value = 12.5D;
```

The type of the variable determines the range and rules of arithmetic. To check the overflow of integers, use checked; for text conversion — TryParse.

## Example 1: simple form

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
        double first = 12.5D;
        double second = 2;
        Console.WriteLine(first + second);
    }
}
```

## Example 2: another practical form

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
        double[] values = [12.5D, 2, 3];
        foreach (double value in values) Console.WriteLine(value);
        Console.WriteLine(double.MaxValue);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
