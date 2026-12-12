[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

対応するグラフィックスおよび入力コンポーネント向けに SDL 3 のネイティブインターフェイスを公開します。

代表的な型 `SDL`.

## 使用する場面

クライアントの SDL 3 提供元の設定とネイティブライブラリの互換性を検証するときは、`SDL` バインディングを確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using SDL3;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `FNA.dll`

## 短い例 · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## 関連項目

- [FNA](https://fna-xna.github.io/)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
