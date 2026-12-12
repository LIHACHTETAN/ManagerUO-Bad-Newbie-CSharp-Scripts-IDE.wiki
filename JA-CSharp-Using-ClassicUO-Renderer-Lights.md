[Українська](CSharp-Using-ClassicUO-Renderer-Lights) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Lights) · [English](EN-CSharp-Using-ClassicUO-Renderer-Lights) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Lights) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Lights) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Lights) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Lights) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Lights) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Lights) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Lights)

# `using ClassicUO.Renderer.Lights;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ゲーム世界の照明用テクスチャです。

代表的な型 `Light`.

## 使用する場面

照明効果の描画前に初期化済みアトラスで対象が利用可能か確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO.Renderer.Lights;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.Renderer.dll`

## 短い例 · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
