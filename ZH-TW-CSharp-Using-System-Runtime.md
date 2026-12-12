[Українська](CSharp-Using-System-Runtime) · [Русский](RU-CSharp-Using-System-Runtime) · [English](EN-CSharp-Using-System-Runtime) · [Deutsch](DE-CSharp-Using-System-Runtime) · [Français](FR-CSharp-Using-System-Runtime) · [Italiano](IT-CSharp-Using-System-Runtime) · [Español](ES-CSharp-Using-System-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime) · [日本語](JA-CSharp-Using-System-Runtime) · [한국어](KO-CSharp-Using-System-Runtime)

# `using System.Runtime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供 CLR 執行階段特性與記憶體回收設定。

代表型別 `GCSettings`.

## 何時使用

效能報告需要記錄處理程序的實際 GC 模式時，可讀取 `GCSettings.IsServerGC`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

## 相關主題

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
