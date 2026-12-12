[Українська](CSharp-Using-System-Text) · [Русский](RU-CSharp-Using-System-Text) · [English](EN-CSharp-Using-System-Text) · [Deutsch](DE-CSharp-Using-System-Text) · [Français](FR-CSharp-Using-System-Text) · [Italiano](IT-CSharp-Using-System-Text) · [Español](ES-CSharp-Using-System-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Text) · [日本語](JA-CSharp-Using-System-Text) · [한국어](KO-CSharp-Using-System-Text)

# `using System.Text;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

組合和編碼文字，並處理 Unicode 純量值。

代表型別 `StringBuilder`.

## 何時使用

以多次附加文字組合報告或記錄，並在迴圈結束後取得最後字串時，可使用 `StringBuilder`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Text;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

## 簡短範例 · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

## 相關主題

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
