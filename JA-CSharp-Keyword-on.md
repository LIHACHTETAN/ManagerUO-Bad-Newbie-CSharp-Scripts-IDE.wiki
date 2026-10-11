[Українська](CSharp-Keyword-on) · [Русский](RU-CSharp-Keyword-on) · [English](EN-CSharp-Keyword-on) · [Deutsch](DE-CSharp-Keyword-on) · [Français](FR-CSharp-Keyword-on) · [Italiano](IT-CSharp-Keyword-on) · [Español](ES-CSharp-Keyword-on) · [繁體中文](ZH-TW-CSharp-Keyword-on) · [日本語](JA-CSharp-Keyword-on) · [한국어](KO-CSharp-Keyword-on)

# C#: `on`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

左キー LINQ が等しい前に結合することを指定します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values join other in new[] { 2 } on n equals other select n;
System.Console.WriteLine(string.Join(",", result));
```

結果:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
join ... on leftKey equals rightKey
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
        var owners = new[] { new { Id = 1, Name = "A" }, new { Id = 2, Name = "B" } };
        var items = new[] { new { OwnerId = 1, Name = "ore" } };
        var query = from owner in owners
                    join item in items on owner.Id equals item.OwnerId into owned
                    from item in owned.DefaultIfEmpty()
                    select $"{owner.Name}:{item?.Name ?? "empty"}";
        foreach (string text in query) Console.WriteLine(text);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/on)。
