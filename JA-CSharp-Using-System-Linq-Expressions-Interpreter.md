[Українська](CSharp-Using-System-Linq-Expressions-Interpreter) · [Русский](RU-CSharp-Using-System-Linq-Expressions-Interpreter) · [English](EN-CSharp-Using-System-Linq-Expressions-Interpreter) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions-Interpreter) · [Français](FR-CSharp-Using-System-Linq-Expressions-Interpreter) · [Italiano](IT-CSharp-Using-System-Linq-Expressions-Interpreter) · [Español](ES-CSharp-Using-System-Linq-Expressions-Interpreter) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions-Interpreter) · [日本語](JA-CSharp-Using-System-Linq-Expressions-Interpreter) · [한국어](KO-CSharp-Using-System-Linq-Expressions-Interpreter)

# `using System.Linq.Expressions.Interpreter;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

式ツリーのインタープリターを支える基盤を含みます。

代表的な型 `LightLambda`.

## 使用する場面

コード生成が制限される環境では、対応する式ツリーに `Compile(preferInterpretation: true)` を使い、対象ランタイムで動作を確かめます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Linq.Expressions.Interpreter;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Linq.Expressions.dll`

## 短い例 · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

## 関連項目

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
