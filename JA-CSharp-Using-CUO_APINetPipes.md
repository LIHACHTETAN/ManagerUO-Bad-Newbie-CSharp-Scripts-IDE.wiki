[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

クライアントアダプターの内部パイプで使うプロトコルの構成要素を含みます。

代表的な型 `PacketTypes`.

## 使用する場面

アダプター内部チャネルの両端を保守するときは、`PacketTypes` でメッセージ型の対応を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using CUO_APINetPipes;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `cuoapi.dll`

## 短い例 · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
