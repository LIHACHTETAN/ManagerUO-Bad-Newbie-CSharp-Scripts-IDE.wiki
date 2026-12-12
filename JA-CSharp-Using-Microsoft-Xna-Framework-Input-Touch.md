[Українська](CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input-Touch)

# `using Microsoft.Xna.Framework.Input.Touch;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

タッチ接点、ジェスチャー、タッチデバイスの機能に関する型です。

代表的な型 `TouchLocationState`.

## 使用する場面

入力アダプターで押下、移動、離す操作の状態変化を扱います。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.Xna.Framework.Input.Touch;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `FNA.dll`

## 短い例 · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

## 関連項目

- [FNA](https://fna-xna.github.io/)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
