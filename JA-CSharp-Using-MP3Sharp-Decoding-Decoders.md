[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders)

# `using MP3Sharp.Decoding.Decoders;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

デコーダーインターフェイスと MPEG の各レイヤーに対応する実装を定義します。

代表的な型 `IFrameDecoder`.

## 使用する場面

特定の MPEG レイヤーを処理するデコーダーを特定するときは、`IFrameDecoder` の実装を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using MP3Sharp.Decoding.Decoders;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `MP3Sharp.dll`

## 短い例 · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

## 関連項目

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
