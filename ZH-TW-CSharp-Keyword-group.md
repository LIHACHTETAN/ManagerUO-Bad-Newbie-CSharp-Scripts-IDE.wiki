[Українська](CSharp-Keyword-group) · [Русский](RU-CSharp-Keyword-group) · [English](EN-CSharp-Keyword-group) · [Deutsch](DE-CSharp-Keyword-group) · [Français](FR-CSharp-Keyword-group) · [Italiano](IT-CSharp-Keyword-group) · [Español](ES-CSharp-Keyword-group) · [繁體中文](ZH-TW-CSharp-Keyword-group) · [日本語](JA-CSharp-Keyword-group) · [한국어](KO-CSharp-Keyword-group)

# C#: `group`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

按 IGrouping<TKey,TElement> 中的按鍵將元素分組。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values group n by n % 2 into groups select groups.Key;
System.Console.WriteLine(string.Join(",", result));
```

結果:

```text
1,0
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
group value by key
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
        string[] names = ["ore", "oak", "wood"];
        var query = from name in names
                    group name by name[0] into grouped
                    orderby grouped.Key descending
                    select new { Letter = grouped.Key, Names = string.Join(",", grouped) };
        foreach (var item in query) Console.WriteLine($"{item.Letter}:{item.Names}");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/group-clause)。
