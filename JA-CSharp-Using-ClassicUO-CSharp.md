[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

スクリプトのコンテキスト、UO インターフェイス、実行用の型です。

代表的な型 `CSharpScriptContext`.

## 使用する場面

実行中のゲームスクリプトで、現在のコンテキストを通して出力します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO.CSharp;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.CSharp.dll`

## 短い例 · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## 実用例 · .csx

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- [C# Scripts IDE](JA-CSharp-IDE)
