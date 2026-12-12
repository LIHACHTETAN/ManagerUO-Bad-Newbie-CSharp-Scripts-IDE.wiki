[Українська](CSharp-Using-ClassicUO) · [Русский](RU-CSharp-Using-ClassicUO) · [English](EN-CSharp-Using-ClassicUO) · [Deutsch](DE-CSharp-Using-ClassicUO) · [Français](FR-CSharp-Using-ClassicUO) · [Italiano](IT-CSharp-Using-ClassicUO) · [Español](ES-CSharp-Using-ClassicUO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO) · [日本語](JA-CSharp-Using-ClassicUO) · [한국어](KO-CSharp-Using-ClassicUO)

# `using ClassicUO;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

グラフィカルクライアントとホストを結びつける基礎型です。

代表的な型 `HostBindings`.

## 使用する場面

HostBindings を通じてビルドのクライアントアダプターを確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `cuo.dll`

## 短い例 · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
