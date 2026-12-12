[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

クエリや動的なルールに用いる、構造を調べられる式ツリーを組み立てます。

代表的な型 `Expression`.

## 使用する場面

クエリビルダーが構造を調べる条件や、デリゲートへのコンパイル前に組み立てる条件には `Expression<Func<…>>` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Linq.Expressions;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Linq.Expressions.dll`
- アセンブリが型を別の DLL に転送 `System.Linq.Expressions.dll`

## 短い例 · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## 関連項目

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
