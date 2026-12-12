[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

クライアントアダプターの低レベルなプラグインコールバックと相互運用用のデータ型を定義します。

代表的な型 `OnCastSpell`.

## 使用する場面

プラグインの呪文詠唱コールバックをクライアントのバージョンに合わせるときは、`OnCastSpell` のシグネチャを確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using CUO_API;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `cuoapi.dll`

## 短い例 · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
