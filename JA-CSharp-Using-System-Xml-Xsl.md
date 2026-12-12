[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

XSLT の引数を設定し、スタイルシートの変換を実行します。

代表的な型 `XsltArgumentList`.

## 使用する場面

レポートごとに項目数の上限を変えるなど、再利用する XSLT 変換に引数を渡すには `XsltArgumentList` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Xml.Xsl;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.Xml.dll`
- アセンブリが型を別の DLL に転送 `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 短い例 · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## 関連項目

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
