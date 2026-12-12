[Українська](CSharp-Using-Microsoft-CSharp) · [Русский](RU-CSharp-Using-Microsoft-CSharp) · [English](EN-CSharp-Using-Microsoft-CSharp) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp) · [Français](FR-CSharp-Using-Microsoft-CSharp) · [Italiano](IT-CSharp-Using-Microsoft-CSharp) · [Español](ES-CSharp-Using-Microsoft-CSharp) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp) · [日本語](JA-CSharp-Using-Microsoft-CSharp) · [한국어](KO-CSharp-Using-Microsoft-CSharp)

# `using Microsoft.CSharp;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

舊式 CodeDOM 原始碼產生器的 C# 提供者。

代表型別 `CSharpCodeProvider`.

## 何時使用

維護既有的 CodeDOM 流程時使用，並參照 System.CodeDom 套件。可直接讀取 FileExtension。

## 引擎中的可用性

- 需要額外的組件參考 `using Microsoft.CSharp;`
- 組件 `System.CodeDom.dll`
- 組件將型別轉送到另一個 DLL `System.CodeDom.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

## 相關主題

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`
