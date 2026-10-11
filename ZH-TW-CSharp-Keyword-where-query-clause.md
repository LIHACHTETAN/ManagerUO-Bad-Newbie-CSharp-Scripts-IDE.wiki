[Українська](CSharp-Keyword-where-query-clause) · [Русский](RU-CSharp-Keyword-where-query-clause) · [English](EN-CSharp-Keyword-where-query-clause) · [Deutsch](DE-CSharp-Keyword-where-query-clause) · [Français](FR-CSharp-Keyword-where-query-clause) · [Italiano](IT-CSharp-Keyword-where-query-clause) · [Español](ES-CSharp-Keyword-where-query-clause) · [繁體中文](ZH-TW-CSharp-Keyword-where-query-clause) · [日本語](JA-CSharp-Keyword-where-query-clause) · [한국어](KO-CSharp-Keyword-where-query-clause)

# C#: `where` — LINQ 子句

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

依邏輯條件過濾LINQ查詢的元素。不是一般限制。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values where n > 1 select n;
System.Console.WriteLine(string.Join(",", result));
```

結果:

```text
2,3
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
where condition
```

查詢在遍歷過程中通常以延遲的方式執行。 ToArray/ToList 將結果捕獲到新集合中。

## 例1：基本形式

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

## 例2：另一種實用形式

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

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-clause)。
