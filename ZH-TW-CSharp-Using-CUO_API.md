[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

定義用戶端配接器的低階外掛回呼與互通資料型別。

代表型別 `OnCastSpell`.

## 何時使用

當外掛程式的施法回呼必須符合用戶端版本時，請檢查 `OnCastSpell` 的簽章。

## 引擎中的可用性

- 明確匯入指示詞 `using CUO_API;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `cuoapi.dll`

## 簡短範例 · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
