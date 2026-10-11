[Українська](CSharp-Keyword-is) · [Русский](RU-CSharp-Keyword-is) · [English](EN-CSharp-Keyword-is) · [Deutsch](DE-CSharp-Keyword-is) · [Français](FR-CSharp-Keyword-is) · [Italiano](IT-CSharp-Keyword-is) · [Español](ES-CSharp-Keyword-is) · [繁體中文](ZH-TW-CSharp-Keyword-is) · [日本語](JA-CSharp-Keyword-is) · [한국어](KO-CSharp-Keyword-is)

# C#: `is`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Tests a value against a type or pattern and can bind matching parts to variables.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

Result:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value is Type variable / value is pattern
```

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
        object value = 12;
        if (value is int number) Console.WriteLine(number + 1);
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values is [1, .., 3]);
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/is).
