[Українська](CSharp-Using-StbRectPackSharp) · [Русский](RU-CSharp-Using-StbRectPackSharp) · [English](EN-CSharp-Using-StbRectPackSharp) · [Deutsch](DE-CSharp-Using-StbRectPackSharp) · [Français](FR-CSharp-Using-StbRectPackSharp) · [Italiano](IT-CSharp-Using-StbRectPackSharp) · [Español](ES-CSharp-Using-StbRectPackSharp) · [繁體中文](ZH-TW-CSharp-Using-StbRectPackSharp) · [日本語](JA-CSharp-Using-StbRectPackSharp) · [한국어](KO-CSharp-Using-StbRectPackSharp)

# `using StbRectPackSharp;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供將矩形配置於紋理圖集的基本元件。

代表型別 `Packer`.

## 何時使用

當多個小型精靈需要在共用材質圖集中配置矩形區域時，可在轉譯程式中使用 `Packer`。

## 引擎中的可用性

- 明確匯入指示詞 `using StbRectPackSharp;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Utility.dll`

## 簡短範例 · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
