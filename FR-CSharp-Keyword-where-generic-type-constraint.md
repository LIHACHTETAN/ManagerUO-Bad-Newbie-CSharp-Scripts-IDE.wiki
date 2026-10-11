[Українська](CSharp-Keyword-where-generic-type-constraint) · [Русский](RU-CSharp-Keyword-where-generic-type-constraint) · [English](EN-CSharp-Keyword-where-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-where-generic-type-constraint) · [Français](FR-CSharp-Keyword-where-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-where-generic-type-constraint) · [Español](ES-CSharp-Keyword-where-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-where-generic-type-constraint) · [日本語](JA-CSharp-Keyword-where-generic-type-constraint) · [한국어](KO-CSharp-Keyword-where-generic-type-constraint)

# C# : `where` — limite du paramètre de type

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Spécifie les exigences des paramètres de type : classe de base, interface, classe/struct, new(), notnull, non géré et autres combinaisons autorisées.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Create<T>() where T : new() => new T();
System.Console.WriteLine(Create<Item>().Name);
class Item { public string Name => "Ore"; }
```

Résultat:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
where T : constraint1, constraint2
```

## Exemple 1 : formulaire de base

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
        Counter counter = Factory.Create<Counter>();
        Console.WriteLine(counter.Value);
    }
}
public class Counter { public int Value => 7; }
public static class Factory { public static T Create<T>() where T : class, new() => new T(); }
```

## Exemple 2 : une autre forme pratique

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
        Console.WriteLine(Values.Sum<Number>());
    }
}
public interface IValue { int Value { get; } }
public readonly struct Number : IValue { public int Value => 5; }
public static class Values { public static int Sum<T>() where T : struct, IValue { T value = new(); return value.Value; } }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint).
