[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics)

# `using Microsoft.Xna.Framework.Graphics;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

繪圖裝置、紋理、效果、攝影機投影及繪製 API。

代表型別 `Viewport`.

## 何時使用

定義疊加畫面的可視區域並計算長寬比。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.Xna.Framework.Graphics;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Renderer.dll`, `FNA.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

## 相關主題

- [FNA](https://fna-xna.github.io/)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
