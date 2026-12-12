[Українська](CSharp-Using-MP3Sharp) · [Русский](RU-CSharp-Using-MP3Sharp) · [English](EN-CSharp-Using-MP3Sharp) · [Deutsch](DE-CSharp-Using-MP3Sharp) · [Français](FR-CSharp-Using-MP3Sharp) · [Italiano](IT-CSharp-Using-MP3Sharp) · [Español](ES-CSharp-Using-MP3Sharp) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp) · [日本語](JA-CSharp-Using-MP3Sharp) · [한국어](KO-CSharp-Using-MP3Sharp)

# `using MP3Sharp;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

MP3 フレームを PCM データにデコードするストリームを提供します。

代表的な型 `MP3Stream`.

## 使用する場面

圧縮 MP3 フレームを PCM に変換して `Stream` で読み取る音声処理には、`MP3Stream` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using MP3Sharp;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `MP3Sharp.dll`

## 短い例 · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

## 関連項目

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
