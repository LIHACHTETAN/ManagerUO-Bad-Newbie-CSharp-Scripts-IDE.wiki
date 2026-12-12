[Українська](CSharp-Using-Microsoft-Xna-Framework) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework) · [English](EN-CSharp-Using-Microsoft-Xna-Framework) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework)

# `using Microsoft.Xna.Framework;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

FNA が提供する XNA 互換の幾何、色、数学の型です。

代表的な型 `Vector2`.

## 使用する場面

地図や画面配置で Vector2 により 2 点間の距離を求めます。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.Xna.Framework;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `FNA.dll`

## 短い例 · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

## 関連項目

- [FNA](https://fna-xna.github.io/)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
