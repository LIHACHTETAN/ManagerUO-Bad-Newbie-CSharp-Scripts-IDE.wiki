[Українська](CSharp-Using-Microsoft-Xna-Framework-Media) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Media) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Media) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Media) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Media) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Media) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Media) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Media) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Media) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Media)

# `using Microsoft.Xna.Framework.Media;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

媒體播放與歌曲或影片的狀態型別。

代表型別 `MediaState`.

## 何時使用

依播放狀態更新指示器。範例表示暫停播放。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.Xna.Framework.Media;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `FNA.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

## 相關主題

- [FNA](https://fna-xna.github.io/)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
