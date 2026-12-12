[Українська](CSharp-Using-System-Xml-Serialization) · [Русский](RU-CSharp-Using-System-Xml-Serialization) · [English](EN-CSharp-Using-System-Xml-Serialization) · [Deutsch](DE-CSharp-Using-System-Xml-Serialization) · [Français](FR-CSharp-Using-System-Xml-Serialization) · [Italiano](IT-CSharp-Using-System-Xml-Serialization) · [Español](ES-CSharp-Using-System-Xml-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Serialization) · [日本語](JA-CSharp-Using-System-Xml-Serialization) · [한국어](KO-CSharp-Using-System-Xml-Serialization)

# `using System.Xml.Serialization;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

將公開的 .NET 資料合約對應至 XML 元素與屬性。

代表型別 `XmlSerializer`.

## 何時使用

用戶端預期 XML 由物件的公開成員或簡單具型別值組成時，可使用 `XmlSerializer`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Serialization;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

## 簡短範例 · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

## 相關主題

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
