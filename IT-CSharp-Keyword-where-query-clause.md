[Українська](CSharp-Keyword-where-query-clause) · [Русский](RU-CSharp-Keyword-where-query-clause) · [English](EN-CSharp-Keyword-where-query-clause) · [Deutsch](DE-CSharp-Keyword-where-query-clause) · [Français](FR-CSharp-Keyword-where-query-clause) · [Italiano](IT-CSharp-Keyword-where-query-clause) · [Español](ES-CSharp-Keyword-where-query-clause) · [繁體中文](ZH-TW-CSharp-Keyword-where-query-clause) · [日本語](JA-CSharp-Keyword-where-query-clause) · [한국어](KO-CSharp-Keyword-where-query-clause)

# C#: `where` — clausola LINQ

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Filtra gli elementi della query LINQ in base a una condizione logica. Non una limitazione generica.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values where n > 1 select n;
System.Console.WriteLine(string.Join(",", result));
```

Risultato:

```text
2,3
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
where condition
```

La query viene solitamente eseguita in modo ritardato durante l'attraversamento. ToArray/ToList cattura il risultato in una nuova raccolta.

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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-clause).
