[Українська](CSharp-Using-System-Runtime-ConstrainedExecution) · [Русский](RU-CSharp-Using-System-Runtime-ConstrainedExecution) · [English](EN-CSharp-Using-System-Runtime-ConstrainedExecution) · [Deutsch](DE-CSharp-Using-System-Runtime-ConstrainedExecution) · [Français](FR-CSharp-Using-System-Runtime-ConstrainedExecution) · [Italiano](IT-CSharp-Using-System-Runtime-ConstrainedExecution) · [Español](ES-CSharp-Using-System-Runtime-ConstrainedExecution) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ConstrainedExecution) · [日本語](JA-CSharp-Using-System-Runtime-ConstrainedExecution) · [한국어](KO-CSharp-Using-System-Runtime-ConstrainedExecution)

# `using System.Runtime.ConstrainedExecution;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含舊版可靠性合約與受條件約束執行的標記。

代表型別 `Cer`.

## 何時使用

移植 .NET Framework 程式碼時，可檢視 `Cer` 與舊版可靠性註記，確認目標執行階段提供的保證。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.ConstrainedExecution;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

## 相關主題

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
