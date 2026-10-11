[Українська](CSharp-Keyword-by) · [Русский](RU-CSharp-Keyword-by) · [English](EN-CSharp-Keyword-by) · [Deutsch](DE-CSharp-Keyword-by) · [Français](FR-CSharp-Keyword-by) · [Italiano](IT-CSharp-Keyword-by) · [Español](ES-CSharp-Keyword-by) · [繁體中文](ZH-TW-CSharp-Keyword-by) · [日本語](JA-CSharp-Keyword-by) · [한국어](KO-CSharp-Keyword-by)

# C#: `by`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Sépare la valeur de l'élément de la clé dans le groupe ... par ... .






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values group n by n % 2 into groups select groups.Key;
System.Console.WriteLine(string.Join(",", result));
```

Résultat:

```text
1,0
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
group value by key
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
        string[] names = ["ore", "oak", "wood"];
        var query = from name in names
                    group name by name[0] into grouped
                    orderby grouped.Key descending
                    select new { Letter = grouped.Key, Names = string.Join(",", grouped) };
        foreach (var item in query) Console.WriteLine($"{item.Letter}:{item.Names}");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/by).
