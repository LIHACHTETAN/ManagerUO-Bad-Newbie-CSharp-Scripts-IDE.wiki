[Українська](CSharp-Using-System-Xml) · [Русский](RU-CSharp-Using-System-Xml) · [English](EN-CSharp-Using-System-Xml) · [Deutsch](DE-CSharp-Using-System-Xml) · [Français](FR-CSharp-Using-System-Xml) · [Italiano](IT-CSharp-Using-System-Xml) · [Español](ES-CSharp-Using-System-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Xml) · [日本語](JA-CSharp-Using-System-Xml) · [한국어](KO-CSharp-Using-System-Xml)

# `using System.Xml;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ストリーミングリーダー、ライター、DOM を使って XML を読み書きします。

代表的な型 `XmlReader`.

## 使用する場面

XML ツリー全体を読み込まずに要素を抽出するときは、`XmlReader` で文書を順次読み取ります。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Xml;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- アセンブリが型を別の DLL に転送 `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 短い例 · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

## 関連項目

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
