[Українська](CSharp-Using-System-Buffers-Binary) · [Русский](RU-CSharp-Using-System-Buffers-Binary) · [English](EN-CSharp-Using-System-Buffers-Binary) · [Deutsch](DE-CSharp-Using-System-Buffers-Binary) · [Français](FR-CSharp-Using-System-Buffers-Binary) · [Italiano](IT-CSharp-Using-System-Buffers-Binary) · [Español](ES-CSharp-Using-System-Buffers-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Binary) · [日本語](JA-CSharp-Using-System-Buffers-Binary) · [한국어](KO-CSharp-Using-System-Buffers-Binary)

# `using System.Buffers.Binary;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

バイト順を指定して基本型を読み書きします。

代表的な型 `BinaryPrimitives`.

## 使用する場面

ヘッダーフィールドをファイル形式で定められたバイト順で読み取ります。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Buffers.Binary;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Memory.dll`, `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

## 関連項目

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`
