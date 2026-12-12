[Українська](CSharp-Using-System-Data-SqlTypes) · [Русский](RU-CSharp-Using-System-Data-SqlTypes) · [English](EN-CSharp-Using-System-Data-SqlTypes) · [Deutsch](DE-CSharp-Using-System-Data-SqlTypes) · [Français](FR-CSharp-Using-System-Data-SqlTypes) · [Italiano](IT-CSharp-Using-System-Data-SqlTypes) · [Español](ES-CSharp-Using-System-Data-SqlTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlTypes) · [日本語](JA-CSharp-Using-System-Data-SqlTypes) · [한국어](KO-CSharp-Using-System-Data-SqlTypes)

# `using System.Data.SqlTypes;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

NULL を許容する整数や小数など、SQL 互換のスカラー型です。

代表的な型 `SqlInt32`.

## 使用する場面

データベースの結果を処理するときに SQL NULL と数値のゼロを区別します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Data.SqlTypes;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Data.Common.dll`
- アセンブリが型を別の DLL に転送 `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## 短い例 · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

## 関連項目

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`
