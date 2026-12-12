[Українська](CSharp-Using-ClassicUO-Utility-Collections) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Collections) · [English](EN-CSharp-Using-ClassicUO-Utility-Collections) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Collections) · [Français](FR-CSharp-Using-ClassicUO-Utility-Collections) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Collections) · [Español](ES-CSharp-Using-ClassicUO-Utility-Collections) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Collections) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Collections) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Collections)

# `using ClassicUO.Utility.Collections;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供雙端佇列、集區清單等用戶端專用容器。

代表型別 `Deque<T>`.

## 何時使用

工作項目需在兩端加入或移除時使用 Deque。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.Utility.Collections;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Utility.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
