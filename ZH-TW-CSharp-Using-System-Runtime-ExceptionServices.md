[Українська](CSharp-Using-System-Runtime-ExceptionServices) · [Русский](RU-CSharp-Using-System-Runtime-ExceptionServices) · [English](EN-CSharp-Using-System-Runtime-ExceptionServices) · [Deutsch](DE-CSharp-Using-System-Runtime-ExceptionServices) · [Français](FR-CSharp-Using-System-Runtime-ExceptionServices) · [Italiano](IT-CSharp-Using-System-Runtime-ExceptionServices) · [Español](ES-CSharp-Using-System-Runtime-ExceptionServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ExceptionServices) · [日本語](JA-CSharp-Using-System-Runtime-ExceptionServices) · [한국어](KO-CSharp-Using-System-Runtime-ExceptionServices)

# `using System.Runtime.ExceptionServices;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

傳遞例外狀況資訊，同時保留其傳播詳細資料。

代表型別 `ExceptionDispatchInfo`.

## 何時使用

若要保留原始堆疊資訊並於稍後重新擲回例外狀況，可使用 `ExceptionDispatchInfo.Capture`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.ExceptionServices;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

## 相關主題

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
