[Українська](CSharp-Using-System-Drawing-Drawing2D) · [Русский](RU-CSharp-Using-System-Drawing-Drawing2D) · [English](EN-CSharp-Using-System-Drawing-Drawing2D) · [Deutsch](DE-CSharp-Using-System-Drawing-Drawing2D) · [Français](FR-CSharp-Using-System-Drawing-Drawing2D) · [Italiano](IT-CSharp-Using-System-Drawing-Drawing2D) · [Español](ES-CSharp-Using-System-Drawing-Drawing2D) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Drawing2D) · [日本語](JA-CSharp-Using-System-Drawing-Drawing2D) · [한국어](KO-CSharp-Using-System-Drawing-Drawing2D)

# `using System.Drawing.Drawing2D;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Windows GDI+ の描画パス、変換、2D レンダリングオプションです。

代表的な型 `SmoothingMode`.

## 使用する場面

System.Drawing.Common でベクター図形を描く前にアンチエイリアスを選択します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Drawing.Drawing2D;`
- アセンブリ `System.Drawing.Common.dll`
- アセンブリが型を別の DLL に転送 `System.Drawing.Common.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

## 関連項目

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`
