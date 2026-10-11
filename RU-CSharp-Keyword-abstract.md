[Українська](CSharp-Keyword-abstract) · [Русский](RU-CSharp-Keyword-abstract) · [English](EN-CSharp-Keyword-abstract) · [Deutsch](DE-CSharp-Keyword-abstract) · [Français](FR-CSharp-Keyword-abstract) · [Italiano](IT-CSharp-Keyword-abstract) · [Español](ES-CSharp-Keyword-abstract) · [繁體中文](ZH-TW-CSharp-Keyword-abstract) · [日本語](JA-CSharp-Keyword-abstract) · [한국어](KO-CSharp-Keyword-abstract)

# C#: `abstract`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Обозначает класс, который не создается непосредственно или член без реализации, обязателен для не-abstract отпрыска.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Shape shape = new Square();
System.Console.WriteLine(shape.Area);
abstract class Shape { public abstract int Area { get; } }
class Square : Shape { public override int Area => 4; }
```

Результат:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
abstract class Base { public abstract void Run(); }
```

## Приклад 1: базова форма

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

## Пример 2: другая практическая форма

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

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract).
