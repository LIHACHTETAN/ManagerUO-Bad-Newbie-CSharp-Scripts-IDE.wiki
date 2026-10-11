[Українська](CSharp-Keyword-with) · [Русский](RU-CSharp-Keyword-with) · [English](EN-CSharp-Keyword-with) · [Deutsch](DE-CSharp-Keyword-with) · [Français](FR-CSharp-Keyword-with) · [Italiano](IT-CSharp-Keyword-with) · [Español](ES-CSharp-Keyword-with) · [繁體中文](ZH-TW-CSharp-Keyword-with) · [日本語](JA-CSharp-Keyword-with) · [한국어](KO-CSharp-Keyword-with)

# C#: `with`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Crée une copie modifiée d'un enregistrement, d'une structure ou d'un objet anonyme. Les liens intégrés sont copiés superficiellement.

## Syntaxe

```csharp
var changed = original with { Member = value };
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
        Person first = new("Archer", 2);
        Person next = first with { Level = 3 };
        Console.WriteLine($"{first.Level}:{next.Level}");
    }
}
public record Person(string Name, int Level);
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
        var first = new { Name = "Ore", Count = 5 };
        var next = first with { Count = 8 };
        Console.WriteLine($"{first.Count}:{next.Count}");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/with).
