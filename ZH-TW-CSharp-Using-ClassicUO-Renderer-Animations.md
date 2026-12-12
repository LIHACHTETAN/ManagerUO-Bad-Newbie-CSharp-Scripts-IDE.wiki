[Українська](CSharp-Using-ClassicUO-Renderer-Animations) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Animations) · [English](EN-CSharp-Using-ClassicUO-Renderer-Animations) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Animations) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Animations) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Animations) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Animations) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Animations) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Animations) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Animations)

# `using ClassicUO.Renderer.Animations;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供遊戲動畫的方向與影格資料。

代表型別 `AnimationDirection`.

## 何時使用

在繪圖診斷檢查單一方向的影格數。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.Renderer.Animations;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Renderer.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
