[Українська](CSharp-Using-System-CodeDom) · [Русский](RU-CSharp-Using-System-CodeDom) · [English](EN-CSharp-Using-System-CodeDom) · [Deutsch](DE-CSharp-Using-System-CodeDom) · [Français](FR-CSharp-Using-System-CodeDom) · [Italiano](IT-CSharp-Using-System-CodeDom) · [Español](ES-CSharp-Using-System-CodeDom) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom) · [日本語](JA-CSharp-Using-System-CodeDom) · [한국어](KO-CSharp-Using-System-CodeDom)

# `using System.CodeDom;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ソースコードをオブジェクトツリーで表す型です。

代表的な型 `CodeTypeDeclaration`.

## 使用する場面

既存の CodeDOM 処理でソースを出力する前に、クラスとメンバーを記述します。System.CodeDom が必要です。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.CodeDom;`
- アセンブリ `System.CodeDom.dll`
- アセンブリが型を別の DLL に転送 `System.CodeDom.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

## 関連項目

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`
