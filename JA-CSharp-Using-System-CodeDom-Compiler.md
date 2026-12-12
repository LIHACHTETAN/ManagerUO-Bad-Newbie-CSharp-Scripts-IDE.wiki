[Українська](CSharp-Using-System-CodeDom-Compiler) · [Русский](RU-CSharp-Using-System-CodeDom-Compiler) · [English](EN-CSharp-Using-System-CodeDom-Compiler) · [Deutsch](DE-CSharp-Using-System-CodeDom-Compiler) · [Français](FR-CSharp-Using-System-CodeDom-Compiler) · [Italiano](IT-CSharp-Using-System-CodeDom-Compiler) · [Español](ES-CSharp-Using-System-CodeDom-Compiler) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom-Compiler) · [日本語](JA-CSharp-Using-System-CodeDom-Compiler) · [한국어](KO-CSharp-Using-System-CodeDom-Compiler)

# `using System.CodeDom.Compiler;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ソース生成器向けのメタデータとツール用型です。GeneratedCodeAttribute はコアランタイムに含まれます。

代表的な型 `GeneratedCodeAttribute`.

## 使用する場面

生成された宣言に生成元ツールの名前とバージョンを記録します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.CodeDom.Compiler;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

## 関連項目

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`
