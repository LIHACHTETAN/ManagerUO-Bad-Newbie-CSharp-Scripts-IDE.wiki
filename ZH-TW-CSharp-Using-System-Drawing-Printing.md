[Українська](CSharp-Using-System-Drawing-Printing) · [Русский](RU-CSharp-Using-System-Drawing-Printing) · [English](EN-CSharp-Using-System-Drawing-Printing) · [Deutsch](DE-CSharp-Using-System-Drawing-Printing) · [Français](FR-CSharp-Using-System-Drawing-Printing) · [Italiano](IT-CSharp-Using-System-Drawing-Printing) · [Español](ES-CSharp-Using-System-Drawing-Printing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Printing) · [日本語](JA-CSharp-Using-System-Drawing-Printing) · [한국어](KO-CSharp-Using-System-Drawing-Printing)

# `using System.Drawing.Printing;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

Windows 版面配置、列印設定與列印工作型別。

代表型別 `Duplex`.

## 何時使用

開啟印表機前可指定裝訂方向或單面列印。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Drawing.Printing;`
- 組件 `System.Drawing.Common.dll`
- 組件將型別轉送到另一個 DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

## 相關主題

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`
