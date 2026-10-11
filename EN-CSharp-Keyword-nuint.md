[Українська](CSharp-Keyword-nuint) · [Русский](RU-CSharp-Keyword-nuint) · [English](EN-CSharp-Keyword-nuint) · [Deutsch](DE-CSharp-Keyword-nuint) · [Français](FR-CSharp-Keyword-nuint) · [Italiano](IT-CSharp-Keyword-nuint) · [Español](ES-CSharp-Keyword-nuint) · [繁體中文](ZH-TW-CSharp-Keyword-nuint) · [日本語](JA-CSharp-Keyword-nuint) · [한국어](KO-CSharp-Keyword-nuint)

# C#: `nuint`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

An unsigned integer of the size of the machine pointer.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nuint amount = 12;
System.Console.WriteLine(amount + 2);
```

Result:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
nuint value = 120;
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
        nuint first = 120;
        nuint second = 2;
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
        nuint[] values = [120, 2, 3];
        foreach (nuint value in values) Console.WriteLine(value);
        Console.WriteLine(nuint.MaxValue);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
