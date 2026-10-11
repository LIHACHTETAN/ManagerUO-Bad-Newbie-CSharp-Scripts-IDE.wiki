[Українська](CSharp-Keyword-or) · [Русский](RU-CSharp-Keyword-or) · [English](EN-CSharp-Keyword-or) · [Deutsch](DE-CSharp-Keyword-or) · [Français](FR-CSharp-Keyword-or) · [Italiano](IT-CSharp-Keyword-or) · [Español](ES-CSharp-Keyword-or) · [繁體中文](ZH-TW-CSharp-Keyword-or) · [日本語](JA-CSharp-Keyword-or) · [한국어](KO-CSharp-Keyword-or)

# C#: `or`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Combines alternative patterns. This is a pattern combinator, separate from the Boolean operator `||`.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 2;
System.Console.WriteLine(value is 1 or 2);
```

Result:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value is pattern1 or pattern2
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
