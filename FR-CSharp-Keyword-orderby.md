[Українська](CSharp-Keyword-orderby) · [Русский](RU-CSharp-Keyword-orderby) · [English](EN-CSharp-Keyword-orderby) · [Deutsch](DE-CSharp-Keyword-orderby) · [Français](FR-CSharp-Keyword-orderby) · [Italiano](IT-CSharp-Keyword-orderby) · [Español](ES-CSharp-Keyword-orderby) · [繁體中文](ZH-TW-CSharp-Keyword-orderby) · [日本語](JA-CSharp-Keyword-orderby) · [한국어](KO-CSharp-Keyword-orderby)

# C#: `orderby`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Trie la séquence LINQ par une ou plusieurs clés.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values orderby n descending select n;
System.Console.WriteLine(string.Join(",", result));
```

Résultat:

```text
3,2,1
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
orderby key1 ascending, key2 descending
```

La requête est généralement exécutée de manière retardée pendant le parcours. ToArray/ToList capture le résultat dans une nouvelle collection.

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

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/orderby-clause).
