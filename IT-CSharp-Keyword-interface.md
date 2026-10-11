[Українська](CSharp-Keyword-interface) · [Русский](RU-CSharp-Keyword-interface) · [English](EN-CSharp-Keyword-interface) · [Deutsch](DE-CSharp-Keyword-interface) · [Français](FR-CSharp-Keyword-interface) · [Italiano](IT-CSharp-Keyword-interface) · [Español](ES-CSharp-Keyword-interface) · [繁體中文](ZH-TW-CSharp-Keyword-interface) · [日本語](JA-CSharp-Keyword-interface) · [한국어](KO-CSharp-Keyword-interface)

# C#: `interface`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Dichiara un contratto di tipo. Supporta membri di istanza, implementazioni predefinite e membri astratti statici.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ILabel item = new Item();
System.Console.WriteLine(item.Label);
interface ILabel { string Label { get; } }
class Item : ILabel { public string Label => "Ore"; }
```

Risultato:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
interface IName { ... }
```

## Esempio 1: forma base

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

## Esempio 2: un'altra forma pratica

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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface).
