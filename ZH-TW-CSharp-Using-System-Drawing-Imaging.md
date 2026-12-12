[Українська](CSharp-Using-System-Drawing-Imaging) · [Русский](RU-CSharp-Using-System-Drawing-Imaging) · [English](EN-CSharp-Using-System-Drawing-Imaging) · [Deutsch](DE-CSharp-Using-System-Drawing-Imaging) · [Français](FR-CSharp-Using-System-Drawing-Imaging) · [Italiano](IT-CSharp-Using-System-Drawing-Imaging) · [Español](ES-CSharp-Using-System-Drawing-Imaging) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Imaging) · [日本語](JA-CSharp-Using-System-Drawing-Imaging) · [한국어](KO-CSharp-Using-System-Drawing-Imaging)

# `using System.Drawing.Imaging;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

點陣圖像素配置、影像編解碼器與轉換型別。

代表型別 `PixelFormat`.

## 何時使用

影像處理需要獨立的 Alpha、紅、綠、藍色頻道時，選擇對應的像素格式。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Drawing.Imaging;`
- 組件 `System.Drawing.Common.dll`
- 組件將型別轉送到另一個 DLL `System.Drawing.Common.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

## 相關主題

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`
