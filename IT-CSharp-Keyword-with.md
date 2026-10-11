[Українська](CSharp-Keyword-with) · [Русский](RU-CSharp-Keyword-with) · [English](EN-CSharp-Keyword-with) · [Deutsch](DE-CSharp-Keyword-with) · [Français](FR-CSharp-Keyword-with) · [Italiano](IT-CSharp-Keyword-with) · [Español](ES-CSharp-Keyword-with) · [繁體中文](ZH-TW-CSharp-Keyword-with) · [日本語](JA-CSharp-Keyword-with) · [한국어](KO-CSharp-Keyword-with)

# C#: `with`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Crea una copia modificata di un record, una struttura o un oggetto anonimo. I collegamenti incorporati vengono copiati superficialmente.

## Sintassi

```csharp
var changed = original with { Member = value };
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
        Person first = new("Archer", 2);
        Person next = first with { Level = 3 };
        Console.WriteLine($"{first.Level}:{next.Level}");
    }
}
public record Person(string Name, int Level);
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
        var first = new { Name = "Ore", Count = 5 };
        var next = first with { Count = 8 };
        Console.WriteLine($"{first.Count}:{next.Count}");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/with).
