[Українська](CSharp-Using-System-Drawing-Design) · [Русский](RU-CSharp-Using-System-Drawing-Design) · [English](EN-CSharp-Using-System-Drawing-Design) · [Deutsch](DE-CSharp-Using-System-Drawing-Design) · [Français](FR-CSharp-Using-System-Drawing-Design) · [Italiano](IT-CSharp-Using-System-Drawing-Design) · [Español](ES-CSharp-Using-System-Drawing-Design) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Design) · [日本語](JA-CSharp-Using-System-Drawing-Design) · [한국어](KO-CSharp-Using-System-Drawing-Design)

# `using System.Drawing.Design;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

デザイン時のグラフィックエディターとツールカテゴリの型です。

代表的な型 `CategoryNameCollection`.

## 使用する場面

Windows のデザインホストを保守する際、グラフィックカテゴリの型を参照します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Drawing.Design;`
- アセンブリ `System.Drawing.Common.dll`
- アセンブリが型を別の DLL に転送 `System.Drawing.Common.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

## 関連項目

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`
