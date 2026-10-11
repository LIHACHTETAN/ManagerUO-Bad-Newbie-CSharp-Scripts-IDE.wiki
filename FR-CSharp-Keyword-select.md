[Українська](CSharp-Keyword-select) · [Русский](RU-CSharp-Keyword-select) · [English](EN-CSharp-Keyword-select) · [Deutsch](DE-CSharp-Keyword-select) · [Français](FR-CSharp-Keyword-select) · [Italiano](IT-CSharp-Keyword-select) · [Español](ES-CSharp-Keyword-select) · [繁體中文](ZH-TW-CSharp-Keyword-select) · [日本語](JA-CSharp-Keyword-select) · [한국어](KO-CSharp-Keyword-select)

# C#: `select`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Génère un résultat pour chaque élément d'une requête LINQ : la valeur elle-même, un nouveau type ou un objet anonyme.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values select n * 2;
System.Console.WriteLine(string.Join(",", result));
```

Résultat:

```text
2,4,6
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
select expression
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

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/select-clause).
