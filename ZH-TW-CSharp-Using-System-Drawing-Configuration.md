[Українська](CSharp-Using-System-Drawing-Configuration) · [Русский](RU-CSharp-Using-System-Drawing-Configuration) · [English](EN-CSharp-Using-System-Drawing-Configuration) · [Deutsch](DE-CSharp-Using-System-Drawing-Configuration) · [Français](FR-CSharp-Using-System-Drawing-Configuration) · [Italiano](IT-CSharp-Using-System-Drawing-Configuration) · [Español](ES-CSharp-Using-System-Drawing-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Configuration) · [日本語](JA-CSharp-Using-System-Drawing-Configuration) · [한국어](KO-CSharp-Using-System-Drawing-Configuration)

# `using System.Drawing.Configuration;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

舊式 System.Drawing 組態中繼資料。

代表型別 `SystemDrawingSection`.

## 何時使用

移植 .NET Framework 應用程式時辨識舊有繪圖設定，並確認目標執行階段需要的參照。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Drawing.Configuration;`
- 組件 `System.Configuration.ConfigurationManager.dll`
- 組件將型別轉送到另一個 DLL `System.Configuration.ConfigurationManager.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

## 相關主題

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`
