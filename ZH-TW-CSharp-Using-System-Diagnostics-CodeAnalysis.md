[Українська](CSharp-Using-System-Diagnostics-CodeAnalysis) · [Русский](RU-CSharp-Using-System-Diagnostics-CodeAnalysis) · [English](EN-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Deutsch](DE-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Français](FR-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Italiano](IT-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Español](ES-CSharp-Using-System-Diagnostics-CodeAnalysis) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-CodeAnalysis) · [日本語](JA-CSharp-Using-System-Diagnostics-CodeAnalysis) · [한국어](KO-CSharp-Using-System-Diagnostics-CodeAnalysis)

# `using System.Diagnostics.CodeAnalysis;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供可為 Null 等編譯器分析屬性。

代表型別 `NotNullWhenAttribute`.

## 何時使用

若 Try 方法成功時保證有輸出值，可在參數加上 NotNullWhen。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Diagnostics.CodeAnalysis;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Diagnostics.CodeAnalysis;

if (TryLabel(" Iron ", out var label)) Console.WriteLine(label.Length);

static bool TryLabel(string input, [NotNullWhen(true)] out string? value)
{
    value = string.IsNullOrWhiteSpace(input) ? null : input.Trim();
    return value is not null;
}
```

## 相關主題

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`
