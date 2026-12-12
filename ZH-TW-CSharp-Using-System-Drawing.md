[Українська](CSharp-Using-System-Drawing) · [Русский](RU-CSharp-Using-System-Drawing) · [English](EN-CSharp-Using-System-Drawing) · [Deutsch](DE-CSharp-Using-System-Drawing) · [Français](FR-CSharp-Using-System-Drawing) · [Italiano](IT-CSharp-Using-System-Drawing) · [Español](ES-CSharp-Using-System-Drawing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing) · [日本語](JA-CSharp-Using-System-Drawing) · [한국어](KO-CSharp-Using-System-Drawing)

# `using System.Drawing;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

二維幾何與色彩。範例使用可攜式基本型別。

代表型別 `Rectangle`.

## 何時使用

繪製或轉交輸入前，判斷某點是否位於介面矩形內。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Drawing;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

## 簡短範例 · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

## 相關主題

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`
