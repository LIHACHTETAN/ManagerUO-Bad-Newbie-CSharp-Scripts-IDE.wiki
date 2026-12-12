[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

設定 XSLT 引數並執行樣式表轉換。

代表型別 `XsltArgumentList`.

## 何時使用

要為可重複使用的 XSLT 轉換傳入引數，例如指定每份報告的項目上限，可使用 `XsltArgumentList`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Xsl;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 簡短範例 · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## 相關主題

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
