[Українська](CSharp-Using-System-Globalization) · [Русский](RU-CSharp-Using-System-Globalization) · [English](EN-CSharp-Using-System-Globalization) · [Deutsch](DE-CSharp-Using-System-Globalization) · [Français](FR-CSharp-Using-System-Globalization) · [Italiano](IT-CSharp-Using-System-Globalization) · [Español](ES-CSharp-Using-System-Globalization) · [繁體中文](ZH-TW-CSharp-Using-System-Globalization) · [日本語](JA-CSharp-Using-System-Globalization) · [한국어](KO-CSharp-Using-System-Globalization)

# `using System.Globalization;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

数値、日付、カレンダーのカルチャ規則です。

代表的な型 `CultureInfo`.

## 使用する場面

保存用の形式には InvariantCulture を指定し、表示には対象のカルチャを指定します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Globalization;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Globalization;

System.Console.WriteLine(typeof(CultureInfo).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Globalization;

decimal amount = decimal.Parse("42.5", CultureInfo.InvariantCulture);
Console.WriteLine(amount.ToString("0.00", CultureInfo.InvariantCulture));
```

## 関連項目

- [Microsoft Learn · System.Globalization](https://learn.microsoft.com/dotnet/api/system.globalization?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.globalization?view=net-10.0`
