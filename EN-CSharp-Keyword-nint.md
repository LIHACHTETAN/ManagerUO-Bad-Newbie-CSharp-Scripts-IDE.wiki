[Українська](CSharp-Keyword-nint) · [Русский](RU-CSharp-Keyword-nint) · [English](EN-CSharp-Keyword-nint) · [Deutsch](DE-CSharp-Keyword-nint) · [Français](FR-CSharp-Keyword-nint) · [Italiano](IT-CSharp-Keyword-nint) · [Español](ES-CSharp-Keyword-nint) · [繁體中文](ZH-TW-CSharp-Keyword-nint) · [日本語](JA-CSharp-Keyword-nint) · [한국어](KO-CSharp-Keyword-nint)

# C#: `nint`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Signed integer The size of the machine pointer.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nint amount = 12;
System.Console.WriteLine(amount + 2);
```

Result:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
nint value = 120;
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
        nint first = 120;
        nint second = 2;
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
        nint[] values = [120, 2, 3];
        foreach (nint value in values) Console.WriteLine(value);
        Console.WriteLine(nint.MaxValue);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
