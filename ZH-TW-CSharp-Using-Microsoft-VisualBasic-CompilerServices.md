[Українська](CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [English](EN-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-CompilerServices)

# `using Microsoft.VisualBasic.CompilerServices;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

在執行階段實作 Visual Basic 編譯器語意的輔助型別。

代表型別 `Conversions`.

## 何時使用

需要保留舊有 Visual Basic 轉換規則的相容性配接器可使用。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.VisualBasic.CompilerServices;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `Microsoft.VisualBasic.Core.dll`
- 組件將型別轉送到另一個 DLL `Microsoft.VisualBasic.Core.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

## 相關主題

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`
