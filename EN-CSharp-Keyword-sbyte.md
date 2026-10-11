[Українська](CSharp-Keyword-sbyte) · [Русский](RU-CSharp-Keyword-sbyte) · [English](EN-CSharp-Keyword-sbyte) · [Deutsch](DE-CSharp-Keyword-sbyte) · [Français](FR-CSharp-Keyword-sbyte) · [Italiano](IT-CSharp-Keyword-sbyte) · [Español](ES-CSharp-Keyword-sbyte) · [繁體中文](ZH-TW-CSharp-Keyword-sbyte) · [日本語](JA-CSharp-Keyword-sbyte) · [한국어](KO-CSharp-Keyword-sbyte)

# C#: `sbyte`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

A signed 8-bit integer, from −128 to 127.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
sbyte amount = 12;
System.Console.WriteLine(amount + 2);
```

Result:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
sbyte value = 12;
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
        sbyte first = 12;
        sbyte second = 2;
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
        sbyte[] values = [12, 2, 3];
        foreach (sbyte value in values) Console.WriteLine(value);
        Console.WriteLine(sbyte.MaxValue);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
