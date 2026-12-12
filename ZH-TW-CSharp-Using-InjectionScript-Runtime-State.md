[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含指令碼執行狀態、具名清單及已儲存的裝備組合。

代表型別 `InjectionRuntimeState`.

## 何時使用

測試引擎內指令碼的具名清單或已儲存裝備組合的存留期間時，可檢查 `InjectionRuntimeState`。

## 引擎中的可用性

- 明確匯入指示詞 `using InjectionScript.Runtime.State;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `InjectionScript.dll`

## 簡短範例 · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
