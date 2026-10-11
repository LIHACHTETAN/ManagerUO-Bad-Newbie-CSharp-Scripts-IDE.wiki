[Українська](CSharp-Keyword-record) · [Русский](RU-CSharp-Keyword-record) · [English](EN-CSharp-Keyword-record) · [Deutsch](DE-CSharp-Keyword-record) · [Français](FR-CSharp-Keyword-record) · [Italiano](IT-CSharp-Keyword-record) · [Español](ES-CSharp-Keyword-record) · [繁體中文](ZH-TW-CSharp-Keyword-record) · [日本語](JA-CSharp-Keyword-record) · [한국어](KO-CSharp-Keyword-record)

# C#: `record`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Declares a type with generated comparison by value, formatting, and with support. record class — reference; record struct — value type.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var first = new Item("ore");
var second = new Item("ore");
System.Console.WriteLine(first == second);
record Item(string Name);
```

Result:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
record Person(string Name); / readonly record struct Point(int X, int Y);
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
        Person first = new("Archer");
        Person second = new("Archer");
        Console.WriteLine(first == second);
    }
}
public record Person(string Name);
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
        Point start = new(2, 3);
        Point next = start with { X = 8 };
        Console.WriteLine($"{start} -> {next}");
    }
}
public readonly record struct Point(int X, int Y);
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records).
