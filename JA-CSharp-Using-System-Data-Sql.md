[Українська](CSharp-Using-System-Data-Sql) · [Русский](RU-CSharp-Using-System-Data-Sql) · [English](EN-CSharp-Using-System-Data-Sql) · [Deutsch](DE-CSharp-Using-System-Data-Sql) · [Français](FR-CSharp-Using-System-Data-Sql) · [Italiano](IT-CSharp-Using-System-Data-Sql) · [Español](ES-CSharp-Using-System-Data-Sql) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Sql) · [日本語](JA-CSharp-Using-System-Data-Sql) · [한국어](KO-CSharp-Using-System-Data-Sql)

# `using System.Data.Sql;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

従来の SQL コマンド通知リクエストのメタデータです。

代表的な型 `SqlNotificationRequest`.

## 使用する場面

既存の SQL Server 連携で、通知リクエストをコマンドに付ける前に内容を点検します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Data.Sql;`
- アセンブリ `System.Data.SqlClient.dll`
- アセンブリが型を別の DLL に転送 `System.Data.SqlClient.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

## 関連項目

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`
