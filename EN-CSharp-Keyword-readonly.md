[Українська](CSharp-Keyword-readonly) · [Русский](RU-CSharp-Keyword-readonly) · [English](EN-CSharp-Keyword-readonly) · [Deutsch](DE-CSharp-Keyword-readonly) · [Français](FR-CSharp-Keyword-readonly) · [Italiano](IT-CSharp-Keyword-readonly) · [Español](ES-CSharp-Keyword-readonly) · [繁體中文](ZH-TW-CSharp-Keyword-readonly) · [日本語](JA-CSharp-Keyword-readonly) · [한국어](KO-CSharp-Keyword-readonly)

# C#: `readonly`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Prohibits field replacement after initialization or constructor; also describes immutable structures and read-only ref access.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item(7).Count);
class Item { public readonly int Count; public Item(int count) { Count = count; } }
```

Result:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
readonly Type field; / readonly struct Type / ref readonly Type
```

a readonly reference to a list does not make the list's elements immutable. For const, the value must be known at compile time.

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
        Settings settings = new("profile");
        Console.WriteLine(settings.Name);
    }
}
public class Settings(string name) { public readonly string Name = name; }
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
        Position position = new(2, 3);
        Console.WriteLine(position.Sum);
    }
}
public readonly struct Position(int x, int y) { public int X { get; } = x; public int Y { get; } = y; public int Sum => X + Y; }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly).
