[Українська](CSharp-Using-System-Configuration-Internal) · [Русский](RU-CSharp-Using-System-Configuration-Internal) · [English](EN-CSharp-Using-System-Configuration-Internal) · [Deutsch](DE-CSharp-Using-System-Configuration-Internal) · [Français](FR-CSharp-Using-System-Configuration-Internal) · [Italiano](IT-CSharp-Using-System-Configuration-Internal) · [Español](ES-CSharp-Using-System-Configuration-Internal) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Internal) · [日本語](JA-CSharp-Using-System-Configuration-Internal) · [한국어](KO-CSharp-Using-System-Configuration-Internal)

# `using System.Configuration.Internal;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

System.Configuration 使用的主機整合合約。

代表型別 `IConfigErrorInfo`.

## 何時使用

透過型別辨識舊式組態主機提供錯誤資訊的介面。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Configuration.Internal;`
- 組件 `System.Configuration.ConfigurationManager.dll`
- 組件將型別轉送到另一個 DLL `System.Configuration.ConfigurationManager.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

## 相關主題

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`
