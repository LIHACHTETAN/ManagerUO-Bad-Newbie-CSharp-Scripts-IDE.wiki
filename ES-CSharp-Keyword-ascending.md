[Українська](CSharp-Keyword-ascending) · [Русский](RU-CSharp-Keyword-ascending) · [English](EN-CSharp-Keyword-ascending) · [Deutsch](DE-CSharp-Keyword-ascending) · [Français](FR-CSharp-Keyword-ascending) · [Italiano](IT-CSharp-Keyword-ascending) · [Español](ES-CSharp-Keyword-ascending) · [繁體中文](ZH-TW-CSharp-Keyword-ascending) · [日本語](JA-CSharp-Keyword-ascending) · [한국어](KO-CSharp-Keyword-ascending)

# C#: `ascending`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Especifica la dirección ascendente de la clave de orden. Esta es la dirección predeterminada, pero se puede escribir explícitamente.

## Sintaxis

```csharp
orderby key ascending
```

La consulta generalmente se ejecuta con retraso durante el recorrido. ToArray/ToList captura el resultado en una nueva colección.

## Ejemplo 1: forma básica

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

## Ejemplo 2: otra forma práctica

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

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/ascending).
