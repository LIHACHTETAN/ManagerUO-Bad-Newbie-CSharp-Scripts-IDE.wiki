[Українська](CSharp-LINQ) · [Русский](RU-CSharp-LINQ) · [English](EN-CSharp-LINQ) · [Deutsch](DE-CSharp-LINQ) · [Français](FR-CSharp-LINQ) · [Italiano](IT-CSharp-LINQ) · [Español](ES-CSharp-LINQ) · [繁體中文](ZH-TW-CSharp-LINQ) · [日本語](JA-CSharp-LINQ) · [한국어](KO-CSharp-LINQ)

# LINQ、データのサンプリングと変換

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

LINQ シーケンスを処理します: `Where` フィルター、 `Select` 変形し、 `OrderBy` 種類、 `GroupBy` グループ、 `Any`/`All` 状態を確認する `Count`/`Sum` 集計。結果が列挙される間、多くの操作は遅延して実行されます。 `ToArray` そして `ToList` 写真をキャプチャします。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

要素がない場合、`First` は例外をスローします。 `FirstOrDefault` はデフォルト値を返します。遅延リクエストを再列挙すると、変更されたデータが再度読み取られる可能性があるため、ゲーム リストのスナップショットを慎重に取得してください。

公式ドキュメント: [LINQ、データの取得と変換 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)。

