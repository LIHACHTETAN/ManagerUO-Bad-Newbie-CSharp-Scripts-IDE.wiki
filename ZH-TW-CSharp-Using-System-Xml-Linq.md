[Українська](CSharp-Using-System-Xml-Linq) · [Русский](RU-CSharp-Using-System-Xml-Linq) · [English](EN-CSharp-Using-System-Xml-Linq) · [Deutsch](DE-CSharp-Using-System-Xml-Linq) · [Français](FR-CSharp-Using-System-Xml-Linq) · [Italiano](IT-CSharp-Using-System-Xml-Linq) · [Español](ES-CSharp-Using-System-Xml-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Linq) · [日本語](JA-CSharp-Using-System-Xml-Linq) · [한국어](KO-CSharp-Using-System-Xml-Linq)

# `using System.Xml.Linq;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示可透過 LINQ 查詢與編輯的 XML 樹狀結構。

代表型別 `XElement`.

## 何時使用

小型 XML 文件可放入記憶體，且呼叫端需要直接存取元素和屬性時，可使用 `XElement`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Linq;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.Linq.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

## 簡短範例 · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

## 相關主題

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
