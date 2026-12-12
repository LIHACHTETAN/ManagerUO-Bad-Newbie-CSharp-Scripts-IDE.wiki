[Українська](CSharp-Using-System-ServiceModel-Syndication) · [Русский](RU-CSharp-Using-System-ServiceModel-Syndication) · [English](EN-CSharp-Using-System-ServiceModel-Syndication) · [Deutsch](DE-CSharp-Using-System-ServiceModel-Syndication) · [Français](FR-CSharp-Using-System-ServiceModel-Syndication) · [Italiano](IT-CSharp-Using-System-ServiceModel-Syndication) · [Español](ES-CSharp-Using-System-ServiceModel-Syndication) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceModel-Syndication) · [日本語](JA-CSharp-Using-System-ServiceModel-Syndication) · [한국어](KO-CSharp-Using-System-ServiceModel-Syndication)

# `using System.ServiceModel.Syndication;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示 RSS 與 Atom 摘要及其項目。

代表型別 `SyndicationFeed`.

## 何時使用

要以 RSS 或 Atom 摘要發布版本更新或公告時，可建立 `SyndicationFeed`。

## 引擎中的可用性

- 需要額外的組件參考 `using System.ServiceModel.Syndication;`
- 組件 `System.ServiceModel.Syndication.dll`
- 組件將型別轉送到另一個 DLL `System.ServiceModel.Syndication.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

## 相關主題

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
