[Українська](CSharp-Using-System-Data-SqlClient) · [Русский](RU-CSharp-Using-System-Data-SqlClient) · [English](EN-CSharp-Using-System-Data-SqlClient) · [Deutsch](DE-CSharp-Using-System-Data-SqlClient) · [Français](FR-CSharp-Using-System-Data-SqlClient) · [Italiano](IT-CSharp-Using-System-Data-SqlClient) · [Español](ES-CSharp-Using-System-Data-SqlClient) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlClient) · [日本語](JA-CSharp-Using-System-Data-SqlClient) · [한국어](KO-CSharp-Using-System-Data-SqlClient)

# `using System.Data.SqlClient;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

従来の SQL Server 向け ADO.NET プロバイダーです。

代表的な型 `SqlConnectionStringBuilder`.

## 使用する場面

既存の System.Data.SqlClient プロジェクトで、ビルダーを使ってプロバイダー固有のオプション名を検証します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Data.SqlClient;`
- アセンブリ `System.Data.SqlClient.dll`
- アセンブリが型を別の DLL に転送 `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

## 関連項目

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`
