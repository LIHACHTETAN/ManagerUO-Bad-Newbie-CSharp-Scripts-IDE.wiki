[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

MPEG Layer III のグラニュールとスケール係数のメタデータを定義します。

代表的な型 `GranuleInfo`.

## 使用する場面

MPEG Layer III のデバッグで、特定のフレームとチャンネルのグラニュール情報を比較するには `GranuleInfo` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using MP3Sharp.Decoding.Decoders.LayerIII;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `MP3Sharp.dll`

## 短い例 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## 関連項目

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
