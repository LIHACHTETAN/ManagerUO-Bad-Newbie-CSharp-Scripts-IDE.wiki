[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供腳本內容、UO 介面及執行階段型別。

代表型別 `CSharpScriptContext`.

## 何時使用

遊戲腳本執行時，透過目前的執行內容寫入腳本輸出。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.CSharp;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.CSharp.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## 實用範例 · .csx

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- [C# Scripts IDE](ZH-TW-CSharp-IDE)
