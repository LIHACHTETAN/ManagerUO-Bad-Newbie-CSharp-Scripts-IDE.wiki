[Українська](CSharp-Using-System-Text-RegularExpressions) · [Русский](RU-CSharp-Using-System-Text-RegularExpressions) · [English](EN-CSharp-Using-System-Text-RegularExpressions) · [Deutsch](DE-CSharp-Using-System-Text-RegularExpressions) · [Français](FR-CSharp-Using-System-Text-RegularExpressions) · [Italiano](IT-CSharp-Using-System-Text-RegularExpressions) · [Español](ES-CSharp-Using-System-Text-RegularExpressions) · [繁體中文](ZH-TW-CSharp-Using-System-Text-RegularExpressions) · [日本語](JA-CSharp-Using-System-Text-RegularExpressions) · [한국어](KO-CSharp-Using-System-Text-RegularExpressions)

# `using System.Text.RegularExpressions;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

パターンを使ってテキストを検索、検証、置換します。

代表的な型 `Regex`.

## 使用する場面

既知の書式のテキストから、カウンター行の数字などを抜き出すには `Regex.Match` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Text.RegularExpressions;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Text.RegularExpressions.dll`
- アセンブリが型を別の DLL に転送 `System.Text.RegularExpressions.dll`

## 短い例 · .cs

```csharp
using System.Text.RegularExpressions;

System.Console.WriteLine(typeof(Regex).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Text.RegularExpressions;
using System;

var match = Regex.Match("ore: 42", @"\d+");
Console.WriteLine(match.Value);
```

## 関連項目

- [Microsoft Learn · System.Text.RegularExpressions](https://learn.microsoft.com/dotnet/api/system.text.regularexpressions?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
