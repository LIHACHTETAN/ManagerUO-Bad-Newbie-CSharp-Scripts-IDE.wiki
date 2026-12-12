[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

描画と入力を扱うコンポーネントが使う SDL 2 のネイティブインターフェイスを公開します。

代表的な型 `SDL`.

## 使用する場面

グラフィカルクライアントのテストでウィンドウや入力を処理するネイティブ提供元を調べるには、SDL 2 の `SDL` バインディングを確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using SDL2;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `FNA.dll`

## 短い例 · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## 関連項目

- [FNA](https://fna-xna.github.io/)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
