[Українська](CSharp-Using-ClassicUO-Renderer-Gumps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Gumps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Gumps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Gumps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Gumps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Gumps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Gumps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Gumps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Gumps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Gumps)

# `using ClassicUO.Renderer.Gumps;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供用戶端 gump 視窗的紋理及精靈。

代表型別 `Gump`.

## 何時使用

從已初始化的圖集讀取精靈寬度以配置面板。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.Renderer.Gumps;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Renderer.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
