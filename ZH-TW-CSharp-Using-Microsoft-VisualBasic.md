[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

與 Visual Basic 共用的字串和轉換函式。

代表型別 `Strings`.

## 何時使用

移植從識別碼尾端取出字元的 Visual Basic 常式，且需要維持原有行為時使用。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.VisualBasic;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `Microsoft.VisualBasic.Core.dll`
- 組件將型別轉送到另一個 DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## 相關主題

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
