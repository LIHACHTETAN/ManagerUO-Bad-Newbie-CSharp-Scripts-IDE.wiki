[Українська](CSharp-Keyword-into) · [Русский](RU-CSharp-Keyword-into) · [English](EN-CSharp-Keyword-into) · [Deutsch](DE-CSharp-Keyword-into) · [Français](FR-CSharp-Keyword-into) · [Italiano](IT-CSharp-Keyword-into) · [Español](ES-CSharp-Keyword-into) · [繁體中文](ZH-TW-CSharp-Keyword-into) · [日本語](JA-CSharp-Keyword-into) · [한국어](KO-CSharp-Keyword-into)

# C#: `into`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Continues a query after group or select, or names the result of a group join.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values group n by n % 2 into groups select groups.Count();
System.Console.WriteLine(string.Join(",", result));
```

Result:

```text
2,1
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
group value by key into groupName ...
```

The query is usually executed in a delayed manner during the traversal. ToArray/ToList captures the result in a new collection.

## Example 1: simple form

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

## Example 2: another practical form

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

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/into).
