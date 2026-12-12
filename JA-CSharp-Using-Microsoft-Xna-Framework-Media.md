[Українська](CSharp-Using-Microsoft-Xna-Framework-Media) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Media) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Media) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Media) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Media) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Media) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Media) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Media) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Media) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Media)

# `using Microsoft.Xna.Framework.Media;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

楽曲や映像の再生と状態を表す型です。

代表的な型 `MediaState`.

## 使用する場面

再生状態に応じて表示を更新します。例では一時停止を表します。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.Xna.Framework.Media;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `FNA.dll`

## 短い例 · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

## 関連項目

- [FNA](https://fna-xna.github.io/)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
