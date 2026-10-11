[Українська](CSharp-Keyword-orderby) · [Русский](RU-CSharp-Keyword-orderby) · [English](EN-CSharp-Keyword-orderby) · [Deutsch](DE-CSharp-Keyword-orderby) · [Français](FR-CSharp-Keyword-orderby) · [Italiano](IT-CSharp-Keyword-orderby) · [Español](ES-CSharp-Keyword-orderby) · [繁體中文](ZH-TW-CSharp-Keyword-orderby) · [日本語](JA-CSharp-Keyword-orderby) · [한국어](KO-CSharp-Keyword-orderby)

# C#: `orderby`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

以一個或多個鍵對 LINQ 序列進行排序。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values orderby n descending select n;
System.Console.WriteLine(string.Join(",", result));
```

結果:

```text
3,2,1
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
orderby key1 ascending, key2 descending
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

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/orderby-clause)。
