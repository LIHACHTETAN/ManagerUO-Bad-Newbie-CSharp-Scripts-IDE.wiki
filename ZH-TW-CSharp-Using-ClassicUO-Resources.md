[Українська](CSharp-Using-ClassicUO-Resources) · [Русский](RU-CSharp-Using-ClassicUO-Resources) · [English](EN-CSharp-Using-ClassicUO-Resources) · [Deutsch](DE-CSharp-Using-ClassicUO-Resources) · [Français](FR-CSharp-Using-ClassicUO-Resources) · [Italiano](IT-CSharp-Using-ClassicUO-Resources) · [Español](ES-CSharp-Using-ClassicUO-Resources) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Resources) · [日本語](JA-CSharp-Using-ClassicUO-Resources) · [한국어](KO-CSharp-Using-ClassicUO-Resources)

# `using ClassicUO.Resources;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供用戶端在地化訊息及介面標籤。

代表型別 `ResGeneral`.

## 何時使用

依目前資源文化設定讀取背包標籤。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.Resources;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `cuo.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
