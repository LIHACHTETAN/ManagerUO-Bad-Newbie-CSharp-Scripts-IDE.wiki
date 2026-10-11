[Українська](CSharp-Keyword-with) · [Русский](RU-CSharp-Keyword-with) · [English](EN-CSharp-Keyword-with) · [Deutsch](DE-CSharp-Keyword-with) · [Français](FR-CSharp-Keyword-with) · [Italiano](IT-CSharp-Keyword-with) · [Español](ES-CSharp-Keyword-with) · [繁體中文](ZH-TW-CSharp-Keyword-with) · [日本語](JA-CSharp-Keyword-with) · [한국어](KO-CSharp-Keyword-with)

# C#: `with`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Erstellt eine geänderte Kopie eines Datensatzes, einer Struktur oder eines anonymen Objekts. Eingebettete Links werden oberflächlich kopiert.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var original = new Item("ore", 1);
var copy = original with { Count = 3 };
System.Console.WriteLine($"{original.Count}:{copy.Count}");
record Item(string Name, int Count);
```

Ergebnis:

```text
1:3
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
var changed = original with { Member = value };
```

## Beispiel 1: Grundform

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

## Beispiel 2: eine weitere praktische Form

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

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/with).
