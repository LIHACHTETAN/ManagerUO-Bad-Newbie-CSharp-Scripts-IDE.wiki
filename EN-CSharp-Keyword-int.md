[Українська](CSharp-Keyword-int) · [Русский](RU-CSharp-Keyword-int) · [English](EN-CSharp-Keyword-int) · [Deutsch](DE-CSharp-Keyword-int) · [Français](FR-CSharp-Keyword-int) · [Italiano](IT-CSharp-Keyword-int) · [Español](ES-CSharp-Keyword-int) · [繁體中文](ZH-TW-CSharp-Keyword-int) · [日本語](JA-CSharp-Keyword-int) · [한국어](KO-CSharp-Keyword-int)

# C#: `int`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Signed 32-bit integer; a typical choice for counters.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int amount = 12;
System.Console.WriteLine(amount + 2);
```

Result:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
int value = 120;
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
        int first = 120;
        int second = 2;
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
        int[] values = [120, 2, 3];
        foreach (int value in values) Console.WriteLine(value);
        Console.WriteLine(int.MaxValue);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
