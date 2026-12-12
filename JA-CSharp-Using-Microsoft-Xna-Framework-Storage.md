[Українська](CSharp-Using-Microsoft-Xna-Framework-Storage) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Storage) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Storage) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Storage) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Storage) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Storage)

# `using Microsoft.Xna.Framework.Storage;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

XNA 互換のストレージデバイスとセーブデータ用コンテナーです。

代表的な型 `StorageContainer`.

## 使用する場面

移植したアプリのセーブ API を確認します。実データにアクセスするにはコンテナーの初期化が必要です。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.Xna.Framework.Storage;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `FNA.dll`

## 短い例 · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

## 関連項目

- [FNA](https://fna-xna.github.io/)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
