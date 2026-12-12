[Українська](CSharp-Using-System-Drawing-Text) · [Русский](RU-CSharp-Using-System-Drawing-Text) · [English](EN-CSharp-Using-System-Drawing-Text) · [Deutsch](DE-CSharp-Using-System-Drawing-Text) · [Français](FR-CSharp-Using-System-Drawing-Text) · [Italiano](IT-CSharp-Using-System-Drawing-Text) · [Español](ES-CSharp-Using-System-Drawing-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Text) · [日本語](JA-CSharp-Using-System-Drawing-Text) · [한국어](KO-CSharp-Using-System-Drawing-Text)

# `using System.Drawing.Text;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

GDI+ 文字轉譯提示與字型集合。

代表型別 `TextRenderingHint`.

## 何時使用

選擇 Windows 繪圖應用程式處理說明文字時的消除鋸齒方式。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Drawing.Text;`
- 組件 `System.Drawing.Common.dll`
- 組件將型別轉送到另一個 DLL `System.Drawing.Common.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

## 相關主題

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`
