[Українська](CSharp-Keyword-group) · [Русский](RU-CSharp-Keyword-group) · [English](EN-CSharp-Keyword-group) · [Deutsch](DE-CSharp-Keyword-group) · [Français](FR-CSharp-Keyword-group) · [Italiano](IT-CSharp-Keyword-group) · [Español](ES-CSharp-Keyword-group) · [繁體中文](ZH-TW-CSharp-Keyword-group) · [日本語](JA-CSharp-Keyword-group) · [한국어](KO-CSharp-Keyword-group)

# C#: `group`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Raggruppa gli elementi per chiave in IGrouping<TKey,TElement>.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values group n by n % 2 into groups select groups.Key;
System.Console.WriteLine(string.Join(",", result));
```

Risultato:

```text
1,0
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
group value by key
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
        string[] names = ["ore", "oak", "wood"];
        var query = from name in names
                    group name by name[0] into grouped
                    orderby grouped.Key descending
                    select new { Letter = grouped.Key, Names = string.Join(",", grouped) };
        foreach (var item in query) Console.WriteLine($"{item.Letter}:{item.Names}");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/group-clause).
