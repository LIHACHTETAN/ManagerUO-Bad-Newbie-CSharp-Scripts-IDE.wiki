[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI)

# `using MP3Sharp.Decoding.Decoders.LayerI;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

MPEG Layer I のサブバンドデコードの実装を含みます。

代表的な型 `SubbandLayer1`.

## 使用する場面

サブバンド処理の不具合を調べるときは、MPEG Layer I のテストデータで `SubbandLayer1` を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using MP3Sharp.Decoding.Decoders.LayerI;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `MP3Sharp.dll`

## 短い例 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

## 関連項目

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
