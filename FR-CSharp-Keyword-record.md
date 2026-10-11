[Українська](CSharp-Keyword-record) · [Русский](RU-CSharp-Keyword-record) · [English](EN-CSharp-Keyword-record) · [Deutsch](DE-CSharp-Keyword-record) · [Français](FR-CSharp-Keyword-record) · [Italiano](IT-CSharp-Keyword-record) · [Español](ES-CSharp-Keyword-record) · [繁體中文](ZH-TW-CSharp-Keyword-record) · [日本語](JA-CSharp-Keyword-record) · [한국어](KO-CSharp-Keyword-record)

# C#: `record`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Déclare un type avec comparaison générée par valeur, formatage et avec prise en charge. classe d'enregistrement - référence ; structure d'enregistrement - valeur type.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var first = new Item("ore");
var second = new Item("ore");
System.Console.WriteLine(first == second);
record Item(string Name);
```

Résultat:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
record Person(string Name); / readonly record struct Point(int X, int Y);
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
        Person first = new("Archer");
        Person second = new("Archer");
        Console.WriteLine(first == second);
    }
}
public record Person(string Name);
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
        Point start = new(2, 3);
        Point next = start with { X = 8 };
        Console.WriteLine($"{start} -> {next}");
    }
}
public readonly record struct Point(int X, int Y);
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records).
