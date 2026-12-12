[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含用於遊戲呼叫、狀態與移動的 Injection 相容性合約。

代表型別 `FollowComparison`.

## 何時使用

當 `Follow` 的停止條件需要將高度或距離與臨界值比較時，使用 `FollowComparison`。

## 引擎中的可用性

- 明確匯入指示詞 `using InjectionScript.Runtime;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `InjectionScript.dll`

## 簡短範例 · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
