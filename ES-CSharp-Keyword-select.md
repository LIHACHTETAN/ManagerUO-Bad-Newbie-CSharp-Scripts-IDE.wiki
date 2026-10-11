[Українська](CSharp-Keyword-select) · [Русский](RU-CSharp-Keyword-select) · [English](EN-CSharp-Keyword-select) · [Deutsch](DE-CSharp-Keyword-select) · [Français](FR-CSharp-Keyword-select) · [Italiano](IT-CSharp-Keyword-select) · [Español](ES-CSharp-Keyword-select) · [繁體中文](ZH-TW-CSharp-Keyword-select) · [日本語](JA-CSharp-Keyword-select) · [한국어](KO-CSharp-Keyword-select)

# C#: `select`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Genera un resultado para cada elemento de una consulta LINQ: el valor en sí, un nuevo tipo o un objeto anónimo.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values select n * 2;
System.Console.WriteLine(string.Join(",", result));
```

Resultado:

```text
2,4,6
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
select expression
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

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/select-clause).
