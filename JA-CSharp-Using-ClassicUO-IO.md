[Українська](CSharp-Using-ClassicUO-IO) · [Русский](RU-CSharp-Using-ClassicUO-IO) · [English](EN-CSharp-Using-ClassicUO-IO) · [Deutsch](DE-CSharp-Using-ClassicUO-IO) · [Français](FR-CSharp-Using-ClassicUO-IO) · [Italiano](IT-CSharp-Using-ClassicUO-IO) · [Español](ES-CSharp-Using-ClassicUO-IO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO) · [日本語](JA-CSharp-Using-ClassicUO-IO) · [한국어](KO-CSharp-Using-ClassicUO-IO)

# `using ClassicUO.IO;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

バイトの読み書きとゲームアーカイブの構造です。

代表的な型 `StackDataReader`.

## 使用する場面

既知のバイナリ形式のフィールドを仕様で定められたバイト順で読み取ります。

## エンジンでの利用可否

- 明示的なディレクティブ `using ClassicUO.IO;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `ClassicUO.IO.dll`

## 短い例 · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
