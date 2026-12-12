[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

領域をメモリにマップし、オフセットを指定してバイナリデータにアクセスします。

代表的な型 `MemoryMappedFile`.

## 使用する場面

バイナリデータの既知のオフセットにあるフィールドを何度も読み書きするときは、範囲がビュー内に収まることを確かめてマップドビューを使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.IO.MemoryMappedFiles;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.IO.MemoryMappedFiles.dll`
- アセンブリが型を別の DLL に転送 `System.IO.MemoryMappedFiles.dll`

## 短い例 · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## 関連項目

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
