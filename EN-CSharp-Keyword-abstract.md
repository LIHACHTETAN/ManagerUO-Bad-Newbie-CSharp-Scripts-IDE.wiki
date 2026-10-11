[Українська](CSharp-Keyword-abstract) · [Русский](RU-CSharp-Keyword-abstract) · [English](EN-CSharp-Keyword-abstract) · [Deutsch](DE-CSharp-Keyword-abstract) · [Français](FR-CSharp-Keyword-abstract) · [Italiano](IT-CSharp-Keyword-abstract) · [Español](ES-CSharp-Keyword-abstract) · [繁體中文](ZH-TW-CSharp-Keyword-abstract) · [日本語](JA-CSharp-Keyword-abstract) · [한국어](KO-CSharp-Keyword-abstract)

# C#: `abstract`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Indicates a class that is not instantiated directly, or a non-implemented member that is required for a non-abstract descendant.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Shape shape = new Square();
System.Console.WriteLine(shape.Area);
abstract class Shape { public abstract int Area { get; } }
class Square : Shape { public override int Area => 4; }
```

Result:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
abstract class Base { public abstract void Run(); }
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
        Entity entity = new Player("Archer");
        Console.WriteLine(entity.Describe());
        Console.WriteLine(entity.Code);
    }
}
public interface ILabel { string Label { get; } }
public abstract class Entity : ILabel
{
    private readonly string name;
    protected Entity(string name) { this.name = name; }
    protected string Name => name;
    internal int Code { get; set; } = 7;
    public virtual string Label => Name;
    public abstract string Describe();
}
public sealed class Player : Entity
{
    public Player(string name) : base(name) { }
    public override string Label => "Player: " + base.Label;
    public override string Describe() => Label;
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
        Shape shape = new Square(3);
        Console.WriteLine(shape.Area);
    }
}
public abstract class Shape { public abstract int Area { get; } }
public sealed class Square(int side) : Shape { public override int Area => side * side; }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract).
