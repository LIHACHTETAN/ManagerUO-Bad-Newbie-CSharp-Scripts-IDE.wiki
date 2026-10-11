[Українська](CSharp-Keyword-struct) · [Русский](RU-CSharp-Keyword-struct) · [English](EN-CSharp-Keyword-struct) · [Deutsch](DE-CSharp-Keyword-struct) · [Français](FR-CSharp-Keyword-struct) · [Italiano](IT-CSharp-Keyword-struct) · [Español](ES-CSharp-Keyword-struct) · [繁體中文](ZH-TW-CSharp-Keyword-struct) · [日本語](JA-CSharp-Keyword-struct) · [한국어](KO-CSharp-Keyword-struct)

# C#: `struct`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Declares value type: The assignment copies the value. Small immutable structures are convenient for coordinates and results.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Point original = new() { X = 2 };
Point copy = original;
copy.X = 9;
System.Console.WriteLine($"{original.X}:{copy.X}");
struct Point { public int X; }
```

Result:

```text
2:9
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
struct Name { ... } / readonly struct Name { ... }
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
        Point first = new(2, 3);
        Point copy = first;
        copy.X = 9;
        Console.WriteLine($"{first.X}:{copy.X}");
    }
}
public struct Point(int x, int y) { public int X = x; public int Y = y; }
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
        Position position = new(2, 4);
        Console.WriteLine(position.X + position.Y);
    }
}
public readonly struct Position(int x, int y) { public int X { get; } = x; public int Y { get; } = y; }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct).
