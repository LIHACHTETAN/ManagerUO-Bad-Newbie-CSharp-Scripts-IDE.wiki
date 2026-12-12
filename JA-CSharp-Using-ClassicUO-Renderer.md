[Українська](CSharp-Using-ClassicUO-Renderer) · [Русский](RU-CSharp-Using-ClassicUO-Renderer) · [English](EN-CSharp-Using-ClassicUO-Renderer) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer) · [Français](FR-CSharp-Using-ClassicUO-Renderer) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer) · [Español](ES-CSharp-Using-ClassicUO-Renderer) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer) · [日本語](JA-CSharp-Using-ClassicUO-Renderer) · [한국어](KO-CSharp-Using-ClassicUO-Renderer)

# `using ClassicUO.Renderer;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

スプライトの記述子、テクスチャアトラス、描画用の補助機能です。

代表的な型 `SpriteInfo`.

## 使用する場面

描画前にスプライトがテクスチャを持つか確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO.Renderer;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.Renderer.dll`

## 短い例 · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
