[Українська](CSharp-Using-System-IO-Compression) · [Русский](RU-CSharp-Using-System-IO-Compression) · [English](EN-CSharp-Using-System-IO-Compression) · [Deutsch](DE-CSharp-Using-System-IO-Compression) · [Français](FR-CSharp-Using-System-IO-Compression) · [Italiano](IT-CSharp-Using-System-IO-Compression) · [Español](ES-CSharp-Using-System-IO-Compression) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Compression) · [日本語](JA-CSharp-Using-System-IO-Compression) · [한국어](KO-CSharp-Using-System-IO-Compression)

# `using System.IO.Compression;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ストリームを圧縮し、ZIP アーカイブを作成または読み取ります。

代表的な型 `ZipArchive`.

## 使用する場面

複数のファイルを 1 つの ZIP にまとめるときは、`ZipArchive.CreateEntry` で各エントリに名前を付け、最後にアーカイブを破棄します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.IO.Compression;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- アセンブリが型を別の DLL に転送 `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

## 短い例 · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

## 関連項目

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
