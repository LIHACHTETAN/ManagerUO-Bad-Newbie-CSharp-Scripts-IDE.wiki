[Українська](CSharp-Using-System-Drawing-Drawing2D) · [Русский](RU-CSharp-Using-System-Drawing-Drawing2D) · [English](EN-CSharp-Using-System-Drawing-Drawing2D) · [Deutsch](DE-CSharp-Using-System-Drawing-Drawing2D) · [Français](FR-CSharp-Using-System-Drawing-Drawing2D) · [Italiano](IT-CSharp-Using-System-Drawing-Drawing2D) · [Español](ES-CSharp-Using-System-Drawing-Drawing2D) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Drawing2D) · [日本語](JA-CSharp-Using-System-Drawing-Drawing2D) · [한국어](KO-CSharp-Using-System-Drawing-Drawing2D)

# `using System.Drawing.Drawing2D;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

Windows GDI+ 的繪圖路徑、轉換與二維轉譯選項。

代表型別 `SmoothingMode`.

## 何時使用

透過 System.Drawing.Common 繪製向量圖案前，選擇消除鋸齒的方式。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Drawing.Drawing2D;`
- 組件 `System.Drawing.Common.dll`
- 組件將型別轉送到另一個 DLL `System.Drawing.Common.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

## 相關主題

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`
