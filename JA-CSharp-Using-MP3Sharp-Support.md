[Українська](CSharp-Using-MP3Sharp-Support) · [Русский](RU-CSharp-Using-MP3Sharp-Support) · [English](EN-CSharp-Using-MP3Sharp-Support) · [Deutsch](DE-CSharp-Using-MP3Sharp-Support) · [Français](FR-CSharp-Using-MP3Sharp-Support) · [Italiano](IT-CSharp-Using-MP3Sharp-Support) · [Español](ES-CSharp-Using-MP3Sharp-Support) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Support) · [日本語](JA-CSharp-Using-MP3Sharp-Support) · [한국어](KO-CSharp-Using-MP3Sharp-Support)

# `using MP3Sharp.Support;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

MP3 デコーダーの実装で使う互換性の補助機能を含みます。

代表的な型 `SupportClass`.

## 使用する場面

互換ヘルパーを使う移植済み MP3 デコーダーコードを保守するときは、`SupportClass` を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using MP3Sharp.Support;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `MP3Sharp.dll`

## 短い例 · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

## 関連項目

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
