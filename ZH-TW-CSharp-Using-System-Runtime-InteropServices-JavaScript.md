[Українська](CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [English](EN-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-JavaScript)

# `using System.Runtime.InteropServices.JavaScript;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

在受支援的瀏覽器或 WebAssembly 執行階段連接 .NET 與 JavaScript。

代表型別 `JSImportAttribute`.

## 何時使用

瀏覽器中的 .NET 應用程式要呼叫匯入的 JavaScript 模組函式時，可在對應的部分宣告加上 `JSImport`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.JavaScript;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Runtime.InteropServices.JavaScript.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

## 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
