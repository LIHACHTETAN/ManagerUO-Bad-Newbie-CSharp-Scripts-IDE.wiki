[Українська](CSharp-Using-System-Configuration-Provider) · [Русский](RU-CSharp-Using-System-Configuration-Provider) · [English](EN-CSharp-Using-System-Configuration-Provider) · [Deutsch](DE-CSharp-Using-System-Configuration-Provider) · [Français](FR-CSharp-Using-System-Configuration-Provider) · [Italiano](IT-CSharp-Using-System-Configuration-Provider) · [Español](ES-CSharp-Using-System-Configuration-Provider) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Provider) · [日本語](JA-CSharp-Using-System-Configuration-Provider) · [한국어](KO-CSharp-Using-System-Configuration-Provider)

# `using System.Configuration.Provider;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

舊式組態提供者登錄的擴充型別。

代表型別 `ProviderCollection`.

## 何時使用

維護既有的 .NET 組態應用程式時，建立具名稱的提供者登錄。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Configuration.Provider;`
- 組件 `System.Configuration.ConfigurationManager.dll`
- 組件將型別轉送到另一個 DLL `System.Configuration.ConfigurationManager.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

## 相關主題

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`
