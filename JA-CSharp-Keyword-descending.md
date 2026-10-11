[Українська](CSharp-Keyword-descending) · [Русский](RU-CSharp-Keyword-descending) · [English](EN-CSharp-Keyword-descending) · [Deutsch](DE-CSharp-Keyword-descending) · [Français](FR-CSharp-Keyword-descending) · [Italiano](IT-CSharp-Keyword-descending) · [Español](ES-CSharp-Keyword-descending) · [繁體中文](ZH-TW-CSharp-Keyword-descending) · [日本語](JA-CSharp-Keyword-descending) · [한국어](KO-CSharp-Keyword-descending)

# C#: `descending`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

orderbyキーの降順方向を指定します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

## 構文

```csharp
orderby key descending
```

クエリは通常、トラバーサル中に遅延して実行されます。 ToArray/ToList は、結果を新しいコレクションにキャプチャします。

## 例 1: 基本形式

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

## 例 2: 別の実用的な形式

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
                    orderby grouped.Key descending
                    select new { Key = grouped.Key, Total = grouped.Sum() };
        foreach (var item in query) Console.WriteLine($"{item.Key}:{item.Total}");
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/descending)。
