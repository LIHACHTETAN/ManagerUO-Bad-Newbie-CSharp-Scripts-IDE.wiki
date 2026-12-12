[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

動的言語のバインディング抽象化と拡張可能なオブジェクト構造です。

代表的な型 `ExpandoObject`.

## 使用する場面

互換性アダプターが実行時にメンバーを追加する一時オブジェクトを作ります。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Dynamic;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Linq.Expressions.dll`
- アセンブリが型を別の DLL に転送 `System.Linq.Expressions.dll`

## 短い例 · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## 関連項目

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
