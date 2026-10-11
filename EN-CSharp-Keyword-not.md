[Українська](CSharp-Keyword-not) · [Русский](RU-CSharp-Keyword-not) · [English](EN-CSharp-Keyword-not) · [Deutsch](DE-CSharp-Keyword-not) · [Français](FR-CSharp-Keyword-not) · [Italiano](IT-CSharp-Keyword-not) · [Español](ES-CSharp-Keyword-not) · [繁體中文](ZH-TW-CSharp-Keyword-not) · [日本語](JA-CSharp-Keyword-not) · [한국어](KO-CSharp-Keyword-not)

# C#: `not`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Negates a pattern. It binds more tightly than the pattern combinators `and` and `or`.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name is not null);
```

Result:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value is not pattern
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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
