[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

從預先載入的資料解析 XML 實體，以明確採用離線處理。

代表型別 `XmlPreloadedResolver`.

## 何時使用

需要從預先載入的副本解析已知 XML 資源時，可使用 `XmlPreloadedResolver`，包括離線處理。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Xml.Resolvers;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 簡短範例 · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## 相關主題

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
