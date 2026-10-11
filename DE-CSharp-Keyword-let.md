[Українська](CSharp-Keyword-let) · [Русский](RU-CSharp-Keyword-let) · [English](EN-CSharp-Keyword-let) · [Deutsch](DE-CSharp-Keyword-let) · [Français](FR-CSharp-Keyword-let) · [Italiano](IT-CSharp-Keyword-let) · [Español](ES-CSharp-Keyword-let) · [繁體中文](ZH-TW-CSharp-Keyword-let) · [日本語](JA-CSharp-Keyword-let) · [한국어](KO-CSharp-Keyword-let)

# C#: `let`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Berechnet einen Zwischenwert für jedes Element der LINQ-Abfrage und gibt ihm einen Namen.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values let doubled = n * 2 select doubled;
System.Console.WriteLine(string.Join(",", result));
```

Ergebnis:

```text
2,4,6
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
let name = expression
```

Die Abfrage wird während des Durchlaufs normalerweise verzögert ausgeführt. ToArray/ToList erfasst das Ergebnis in einer neuen Sammlung.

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
        var items = new[] { new { Id = 1, Name = "ore" }, new { Id = 2, Name = "wood" } };
        var counts = new[] { new { Id = 1, Count = 4 }, new { Id = 2, Count = 2 } };
        var query = from item in items
                    join count in counts on item.Id equals count.Id
                    let total = count.Count * 2
                    where total > 3
                    orderby total descending, item.Name ascending
                    select new { item.Name, Total = total };
        foreach (var item in query) Console.WriteLine($"{item.Name}:{item.Total}");
    }
}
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
        int[] values = [1, 2, 3, 4, 5];
        var query = from value in values
                    let parity = value % 2
                    group value by parity into grouped
                    where grouped.Any()
                    orderby grouped.Key ascending
                    select new { Key = grouped.Key, Total = grouped.Sum() };
        foreach (var item in query) Console.WriteLine($"{item.Key}:{item.Total}");
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/let-clause).
