[Українська](CSharp-Using-System-Reflection-Metadata-Ecma335) · [Русский](RU-CSharp-Using-System-Reflection-Metadata-Ecma335) · [English](EN-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Français](FR-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Español](ES-CSharp-Using-System-Reflection-Metadata-Ecma335) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata-Ecma335) · [日本語](JA-CSharp-Using-System-Reflection-Metadata-Ecma335) · [한국어](KO-CSharp-Using-System-Reflection-Metadata-Ecma335)

# `using System.Reflection.Metadata.Ecma335;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ECMA-335 のメタデータテーブルとトークンを作成またはデコードします。

代表的な型 `MetadataBuilder`.

## 使用する場面

.NET メタデータテーブルの行に使う文字列ヒープのハンドルは `MetadataBuilder.GetOrAddString` で取得します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Reflection.Metadata.Ecma335;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Reflection.Metadata.dll`

## 短い例 · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

## 関連項目

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
