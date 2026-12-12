[Українська](CSharp-Using-System-Data-Odbc) · [Русский](RU-CSharp-Using-System-Data-Odbc) · [English](EN-CSharp-Using-System-Data-Odbc) · [Deutsch](DE-CSharp-Using-System-Data-Odbc) · [Français](FR-CSharp-Using-System-Data-Odbc) · [Italiano](IT-CSharp-Using-System-Data-Odbc) · [Español](ES-CSharp-Using-System-Data-Odbc) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Odbc) · [日本語](JA-CSharp-Using-System-Data-Odbc) · [한국어](KO-CSharp-Using-System-Data-Odbc)

# `using System.Data.Odbc;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ODBC で構成したデータソース向けの ADO.NET プロバイダーです。

代表的な型 `OdbcParameter`.

## 使用する場面

ODBC パッケージと対応ドライバーを備えたアプリで型付きパラメーターを作成します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Data.Odbc;`
- アセンブリ `System.Data.Odbc.dll`
- アセンブリが型を別の DLL に転送 `System.Data.Odbc.dll`, `System.Security.Permissions.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Data.Odbc;

System.Console.WriteLine(typeof(OdbcParameter).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Data.Odbc;

var quantity = new OdbcParameter("quantity", OdbcType.Int) { Value = 42 };
Console.WriteLine(quantity.OdbcType);
```

## 関連項目

- [Microsoft Learn · System.Data.Odbc](https://learn.microsoft.com/dotnet/api/system.data.odbc?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc?view=dotnet-plat-ext-10.0`
