[Українська](CSharp-Using-System-Xml-Xsl-Runtime) · [Русский](RU-CSharp-Using-System-Xml-Xsl-Runtime) · [English](EN-CSharp-Using-System-Xml-Xsl-Runtime) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl-Runtime) · [Français](FR-CSharp-Using-System-Xml-Xsl-Runtime) · [Italiano](IT-CSharp-Using-System-Xml-Xsl-Runtime) · [Español](ES-CSharp-Using-System-Xml-Xsl-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl-Runtime) · [日本語](JA-CSharp-Using-System-Xml-Xsl-Runtime) · [한국어](KO-CSharp-Using-System-Xml-Xsl-Runtime)

# `using System.Xml.Xsl.Runtime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含執行樣式表所產生程式碼的基礎設施。

代表型別 `XmlQueryRuntime`.

## 何時使用

診斷已編譯 XSLT 的內部行為時，可檢查 `XmlQueryRuntime`，一般轉換則通常使用 `XslCompiledTransform`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Xsl.Runtime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`

## 簡短範例 · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

## 相關主題

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
