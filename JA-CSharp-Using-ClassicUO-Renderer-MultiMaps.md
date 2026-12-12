[Українська](CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-MultiMaps)

# `using ClassicUO.Renderer.MultiMaps;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

拡張地図の描画用リソースです。

代表的な型 `MultiMap`.

## 使用する場面

初期化済みの地図と描画デバイスでプレビューを作り、使用後にテクスチャを破棄します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO.Renderer.MultiMaps;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.Renderer.dll`

## 短い例 · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO.Renderer.MultiMaps;

static int PreviewWidth(MultiMap? atlas)
{
    if (atlas is null) return 0;
    var image = atlas.GetMap(0, 128, 128, 0, 0, 128, 128);
    using var texture = image.Texture;
    return texture?.Width ?? 0;
}

Console.WriteLine(PreviewWidth(null));
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
