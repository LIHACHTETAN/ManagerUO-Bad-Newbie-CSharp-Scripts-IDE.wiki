[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

インメモリのリレーショナルテーブル、データセット、データ関連の列挙型です。

代表的な型 `DataTable`.

## 使用する場面

ツールでレポートやエクスポートを準備するときに表形式の結果を取りまとめます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Data;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Data.Common.dll`
- アセンブリが型を別の DLL に転送 `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## 短い例 · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## 関連項目

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
