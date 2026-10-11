[Українська](CSharp-LINQ) · [Русский](RU-CSharp-LINQ) · [English](EN-CSharp-LINQ) · [Deutsch](DE-CSharp-LINQ) · [Français](FR-CSharp-LINQ) · [Italiano](IT-CSharp-LINQ) · [Español](ES-CSharp-LINQ) · [繁體中文](ZH-TW-CSharp-LINQ) · [日本語](JA-CSharp-LINQ) · [한국어](KO-CSharp-LINQ)

# LINQ，資料取樣與轉換

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

LINQ 處理序列： `Where` 過濾器， `Select` 轉變， `OrderBy` 排序， `GroupBy` 團體， `Any`/`All` 檢查狀況 `Count`/`Sum` 總計的。許多操作在枚舉結果時延遲執行； `ToArray` 和 `ToList` 捕捉照片。




<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var selected = values.Where(value => value > 1);
System.Console.WriteLine(string.Join(",", selected));
```

結果:

```text
2,3
```

<!-- SIMPLE-CSharp-END -->

```csharp
int[] amounts = [1, 5, 2, 10];
var selected = amounts.Where(value => value >= 5).OrderBy(value => value).ToArray();
UO.Print(string.Join(", ", selected));
```

```csharp
var entries = new[]
{
    new { Name = "ore", Amount = 2 },
    new { Name = "wood", Amount = 3 },
    new { Name = "ore", Amount = 4 }
};
var totals = from entry in entries
             group entry by entry.Name into groupValue
             select new { Name = groupValue.Key, Total = groupValue.Sum(value => value.Amount) };
foreach (var total in totals)
{
    UO.Print($"{total.Name}: {total.Total}");
}
```

`First` 若沒有元素則拋出異常； `FirstOrDefault` 傳回預設值。重新枚舉延遲的請求可能會再次讀取更改的數據，因此請仔細拍攝遊戲清單的快照。

官方文件：[LINQ，資料檢索與轉換 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)。

