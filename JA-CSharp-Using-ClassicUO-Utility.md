[Українська](CSharp-Using-ClassicUO-Utility) · [Русский](RU-CSharp-Using-ClassicUO-Utility) · [English](EN-CSharp-Using-ClassicUO-Utility) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility) · [Français](FR-CSharp-Using-ClassicUO-Utility) · [Italiano](IT-CSharp-Using-ClassicUO-Utility) · [Español](ES-CSharp-Using-ClassicUO-Utility) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility) · [日本語](JA-CSharp-Using-ClassicUO-Utility) · [한국어](KO-CSharp-Using-ClassicUO-Utility)

# `using ClassicUO.Utility;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

クライアントのバージョン、文字列、色、メモリーの共通機能です。

代表的な型 `ClientVersion`.

## 使用する場面

複数のクライアント形式を扱うツールでバージョン識別子を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO.Utility;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.Utility.dll`

## 短い例 · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
