[Українська](CSharp-Keyword-interface) · [Русский](RU-CSharp-Keyword-interface) · [English](EN-CSharp-Keyword-interface) · [Deutsch](DE-CSharp-Keyword-interface) · [Français](FR-CSharp-Keyword-interface) · [Italiano](IT-CSharp-Keyword-interface) · [Español](ES-CSharp-Keyword-interface) · [繁體中文](ZH-TW-CSharp-Keyword-interface) · [日本語](JA-CSharp-Keyword-interface) · [한국어](KO-CSharp-Keyword-interface)

# C#: `interface`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Объявляет контракт типа. Поддерживает члены экземпляра, реализации по умолчанию и static abstract члены.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ILabel item = new Item();
System.Console.WriteLine(item.Label);
interface ILabel { string Label { get; } }
class Item : ILabel { public string Label => "Ore"; }
```

Результат:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
interface IName { ... }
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
        Console.WriteLine(MathFactory.Get<Number>());
    }
}
public interface IValue<T> where T : IValue<T> { static abstract int Value { get; } }
public struct Number : IValue<Number> { public static int Value => 12; }
public static class MathFactory { public static int Get<T>() where T : IValue<T> => T.Value; }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface).
