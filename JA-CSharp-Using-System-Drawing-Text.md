[Українська](CSharp-Using-System-Drawing-Text) · [Русский](RU-CSharp-Using-System-Drawing-Text) · [English](EN-CSharp-Using-System-Drawing-Text) · [Deutsch](DE-CSharp-Using-System-Drawing-Text) · [Français](FR-CSharp-Using-System-Drawing-Text) · [Italiano](IT-CSharp-Using-System-Drawing-Text) · [Español](ES-CSharp-Using-System-Drawing-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Text) · [日本語](JA-CSharp-Using-System-Drawing-Text) · [한국어](KO-CSharp-Using-System-Drawing-Text)

# `using System.Drawing.Text;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

GDI+ のテキスト描画ヒントとフォントコレクションです。

代表的な型 `TextRenderingHint`.

## 使用する場面

Windows の描画アプリでキャプションのアンチエイリアス方式を選びます。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Drawing.Text;`
- アセンブリ `System.Drawing.Common.dll`
- アセンブリが型を別の DLL に転送 `System.Drawing.Common.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

## 関連項目

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`
