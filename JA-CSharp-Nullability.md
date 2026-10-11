[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null、null許容型とチェック

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

値タイプの `T?` には、値は許可されません (例: `int?`)。参照型の NULL 許容アノテーションは、コンパイラーが `null` への潜在的な参照を見つけるのに役立ちます。自動実行時チェックは追加されません。 `?.` は条件付きアクセスを実行し、`??` は置換を指定し、`??=` は`null` で割り当てます。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

結果:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

`!` 演算子は null 解析警告を抑制しますが、例外は防止しません。 Null 許容値タイプの場合は、`HasValue` を確認するか、ワイルドカードを使用するか、`GetValueOrDefault` を使用します。オブジェクトの欠落と数値のゼロは異なる状態です。

公式ドキュメント: [null、null 許容型とチェック - Microsoft 学習](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references)。

