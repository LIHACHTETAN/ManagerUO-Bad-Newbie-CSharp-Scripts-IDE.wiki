[Українська](CSharp-Using-System-Diagnostics-SymbolStore) · [Русский](RU-CSharp-Using-System-Diagnostics-SymbolStore) · [English](EN-CSharp-Using-System-Diagnostics-SymbolStore) · [Deutsch](DE-CSharp-Using-System-Diagnostics-SymbolStore) · [Français](FR-CSharp-Using-System-Diagnostics-SymbolStore) · [Italiano](IT-CSharp-Using-System-Diagnostics-SymbolStore) · [Español](ES-CSharp-Using-System-Diagnostics-SymbolStore) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-SymbolStore) · [日本語](JA-CSharp-Using-System-Diagnostics-SymbolStore) · [한국어](KO-CSharp-Using-System-Diagnostics-SymbolStore)

# `using System.Diagnostics.SymbolStore;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

偵錯符號存放區的合約與權杖型別。

代表型別 `SymbolToken`.

## 何時使用

維護舊式符號處理工具時，可傳遞或檢查中繼資料的符號權杖。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Diagnostics.SymbolStore;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

## 相關主題

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`
