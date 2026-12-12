[Українська](CSharp-Using-System-Formats-Tar) · [Русский](RU-CSharp-Using-System-Formats-Tar) · [English](EN-CSharp-Using-System-Formats-Tar) · [Deutsch](DE-CSharp-Using-System-Formats-Tar) · [Français](FR-CSharp-Using-System-Formats-Tar) · [Italiano](IT-CSharp-Using-System-Formats-Tar) · [Español](ES-CSharp-Using-System-Formats-Tar) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Tar) · [日本語](JA-CSharp-Using-System-Formats-Tar) · [한국어](KO-CSharp-Using-System-Formats-Tar)

# `using System.Formats.Tar;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

TAR アーカイブのヘッダーとエントリデータを読み書きする型です。

代表的な型 `TarWriter`.

## 使用する場面

保存や送信に先立ち、小さなアーカイブをメモリ上で作成します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Formats.Tar;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Formats.Tar.dll`

## 短い例 · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

## 関連項目

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`
