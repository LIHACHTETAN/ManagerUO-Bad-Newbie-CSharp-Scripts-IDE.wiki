[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示偵錯工具的快照、觀察到的呼叫與中斷點。

代表型別 `DebugVariableSnapshot`.

## 何時使用

用 `DebugVariableSnapshot` 在偵錯工具中顯示於中斷點擷取的變數值。

## 引擎中的可用性

- 明確匯入指示詞 `using InjectionScript.Debugging;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `InjectionScript.dll`

## 簡短範例 · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
