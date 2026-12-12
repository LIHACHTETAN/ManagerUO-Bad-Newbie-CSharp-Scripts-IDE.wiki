[Українська](CSharp-Using-System-Runtime-CompilerServices) · [Русский](RU-CSharp-Using-System-Runtime-CompilerServices) · [English](EN-CSharp-Using-System-Runtime-CompilerServices) · [Deutsch](DE-CSharp-Using-System-Runtime-CompilerServices) · [Français](FR-CSharp-Using-System-Runtime-CompilerServices) · [Italiano](IT-CSharp-Using-System-Runtime-CompilerServices) · [Español](ES-CSharp-Using-System-Runtime-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-CompilerServices) · [日本語](JA-CSharp-Using-System-Runtime-CompilerServices) · [한국어](KO-CSharp-Using-System-Runtime-CompilerServices)

# `using System.Runtime.CompilerServices;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供編譯器與執行階段使用的屬性和輔助功能。

代表型別 `CallerMemberNameAttribute`.

## 何時使用

若要讓記錄輔助函式自動取得呼叫端成員名稱，請在選擇性參數上加上 `[CallerMemberName]`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.CompilerServices;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- 組件將型別轉送到另一個 DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

## 相關主題

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
