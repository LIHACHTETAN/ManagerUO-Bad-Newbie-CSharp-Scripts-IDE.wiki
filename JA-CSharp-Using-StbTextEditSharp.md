[Українська](CSharp-Using-StbTextEditSharp) · [Русский](RU-CSharp-Using-StbTextEditSharp) · [English](EN-CSharp-Using-StbTextEditSharp) · [Deutsch](DE-CSharp-Using-StbTextEditSharp) · [Français](FR-CSharp-Using-StbTextEditSharp) · [Italiano](IT-CSharp-Using-StbTextEditSharp) · [Español](ES-CSharp-Using-StbTextEditSharp) · [繁體中文](ZH-TW-CSharp-Using-StbTextEditSharp) · [日本語](JA-CSharp-Using-StbTextEditSharp) · [한국어](KO-CSharp-Using-StbTextEditSharp)

# `using StbTextEditSharp;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

テキストコントロールの編集状態、カーソル、選択、取り消しを扱う構成要素を提供します。

代表的な型 `TextEdit`.

## 使用する場面

独自の入力欄でカーソルの移動、選択、元に戻す操作を文字描画と独立して管理するときは、`TextEdit` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using StbTextEditSharp;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.Utility.dll`

## 短い例 · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
