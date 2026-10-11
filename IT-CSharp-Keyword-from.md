[Українська](CSharp-Keyword-from) · [Русский](RU-CSharp-Keyword-from) · [English](EN-CSharp-Keyword-from) · [Deutsch](DE-CSharp-Keyword-from) · [Français](FR-CSharp-Keyword-from) · [Italiano](IT-CSharp-Keyword-from) · [Español](ES-CSharp-Keyword-from) · [繁體中文](ZH-TW-CSharp-Keyword-from) · [日本語](JA-CSharp-Keyword-from) · [한국어](KO-CSharp-Keyword-from)

# C#: `from`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Avvia una query LINQ o aggiunge l'attraversamento di sequenze annidate. Il nome della variabile di intervallo è disponibile con le seguenti clausole.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values select n;
System.Console.WriteLine(string.Join(",", result));
```

Risultato:

```text
1,2,3
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
from item in items ...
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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/from-clause).
