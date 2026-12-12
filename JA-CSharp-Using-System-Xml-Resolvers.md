[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

事前に読み込んだデータから XML エンティティを解決し、明示的にオフラインで処理します。

代表的な型 `XmlPreloadedResolver`.

## 使用する場面

既知の XML リソースを事前読み込み済みのコピーから解決するときは、オフライン処理も含めて `XmlPreloadedResolver` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Xml.Resolvers;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.Xml.dll`
- アセンブリが型を別の DLL に転送 `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 短い例 · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## 関連項目

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
