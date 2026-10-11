[Українська](CSharp-Keyword-static) · [Русский](RU-CSharp-Keyword-static) · [English](EN-CSharp-Keyword-static) · [Deutsch](DE-CSharp-Keyword-static) · [Français](FR-CSharp-Keyword-static) · [Italiano](IT-CSharp-Keyword-static) · [Español](ES-CSharp-Keyword-static) · [繁體中文](ZH-TW-CSharp-Keyword-static) · [日本語](JA-CSharp-Keyword-static) · [한국어](KO-CSharp-Keyword-static)

# C#: `static`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Binds a member to a type instead of an instance. static class contains only static members; static lambda does not capture local variables.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Tools.Double(4));
static class Tools { public static int Double(int x) => x * 2; }
```

Result:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
static class Tools { public static int Value { get; } }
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
        Console.WriteLine(Tools.Double(6));
    }
}
public static class Tools { public static int Double(int value) => value * 2; }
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
        Console.WriteLine(values.Select(static value => value * value).Sum());
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static).
