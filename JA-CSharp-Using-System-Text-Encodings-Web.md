[Українська](CSharp-Using-System-Text-Encodings-Web) · [Русский](RU-CSharp-Using-System-Text-Encodings-Web) · [English](EN-CSharp-Using-System-Text-Encodings-Web) · [Deutsch](DE-CSharp-Using-System-Text-Encodings-Web) · [Français](FR-CSharp-Using-System-Text-Encodings-Web) · [Italiano](IT-CSharp-Using-System-Text-Encodings-Web) · [Español](ES-CSharp-Using-System-Text-Encodings-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Encodings-Web) · [日本語](JA-CSharp-Using-System-Text-Encodings-Web) · [한국어](KO-CSharp-Using-System-Text-Encodings-Web)

# `using System.Text.Encodings.Web;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

HTML、JavaScript、URL 向けにテキストをエスケープします。

代表的な型 `HtmlEncoder`.

## 使用する場面

HTML 内で `<` のような文字をテキストとして表示するには、プレーンテキストを `HtmlEncoder` でエンコードします。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Text.Encodings.Web;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Text.Encodings.Web.dll`

## 短い例 · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

## 関連項目

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
