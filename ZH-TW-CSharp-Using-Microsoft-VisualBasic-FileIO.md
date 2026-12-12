[Українська](CSharp-Using-Microsoft-VisualBasic-FileIO) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-FileIO) · [English](EN-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-FileIO) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-FileIO) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-FileIO) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-FileIO)

# `using Microsoft.VisualBasic.FileIO;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供 Visual Basic 的文字解析及檔案操作。

代表型別 `TextFieldParser`.

## 何時使用

使用 TextFieldParser 讀取帶引號的 CSV 欄位。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.VisualBasic.FileIO;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `Microsoft.VisualBasic.Core.dll`
- 組件將型別轉送到另一個 DLL `Microsoft.VisualBasic.Core.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

## 相關主題

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`
