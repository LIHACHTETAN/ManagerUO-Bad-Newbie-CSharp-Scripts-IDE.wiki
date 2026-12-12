[Українська](CSharp-Using-System-Xml) · [Русский](RU-CSharp-Using-System-Xml) · [English](EN-CSharp-Using-System-Xml) · [Deutsch](DE-CSharp-Using-System-Xml) · [Français](FR-CSharp-Using-System-Xml) · [Italiano](IT-CSharp-Using-System-Xml) · [Español](ES-CSharp-Using-System-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Xml) · [日本語](JA-CSharp-Using-System-Xml) · [한국어](KO-CSharp-Using-System-Xml)

# `using System.Xml;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

使用串流讀取器、寫入器及 DOM 讀寫 XML。

代表型別 `XmlReader`.

## 何時使用

需以串流巡覽 XML 並擷取個別元素，無須載入整棵樹狀結構時，可使用 `XmlReader`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Xml;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 簡短範例 · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

## 相關主題

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
