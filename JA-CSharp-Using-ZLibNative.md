[Українська](CSharp-Using-ZLibNative) · [Русский](RU-CSharp-Using-ZLibNative) · [English](EN-CSharp-Using-ZLibNative) · [Deutsch](DE-CSharp-Using-ZLibNative) · [Français](FR-CSharp-Using-ZLibNative) · [Italiano](IT-CSharp-Using-ZLibNative) · [Español](ES-CSharp-Using-ZLibNative) · [繁體中文](ZH-TW-CSharp-Using-ZLibNative) · [日本語](JA-CSharp-Using-ZLibNative) · [한국어](KO-CSharp-Using-ZLibNative)

# `using ZLibNative;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

エンジンのネイティブ統合コード向けに zlib 圧縮をラップします。

代表的な型 `ZLIBStream`.

## 使用する場面

クライアントが読み込むネイティブ圧縮ラッパーを調べるには、`ZLIBStream` を定義するアセンブリを確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ZLibNative;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.Utility.dll`

## 短い例 · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
