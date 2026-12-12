[Українська](CSharp-Using-Microsoft-SqlServer-Server) · [Русский](RU-CSharp-Using-Microsoft-SqlServer-Server) · [English](EN-CSharp-Using-Microsoft-SqlServer-Server) · [Deutsch](DE-CSharp-Using-Microsoft-SqlServer-Server) · [Français](FR-CSharp-Using-Microsoft-SqlServer-Server) · [Italiano](IT-CSharp-Using-Microsoft-SqlServer-Server) · [Español](ES-CSharp-Using-Microsoft-SqlServer-Server) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-SqlServer-Server) · [日本語](JA-CSharp-Using-Microsoft-SqlServer-Server) · [한국어](KO-CSharp-Using-Microsoft-SqlServer-Server)

# `using Microsoft.SqlServer.Server;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

従来の SQL Server レコード、メタデータ、ユーザー定義型の補助型です。

代表的な型 `SqlMetaData`.

## 使用する場面

既存の System.Data.SqlClient プロジェクトでテーブル値パラメーターのスキーマを表すときに使います。プロバイダーのパッケージを確認します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using Microsoft.SqlServer.Server;`
- アセンブリ `System.Data.SqlClient.dll`
- アセンブリが型を別の DLL に転送 `System.Data.SqlClient.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

## 関連項目

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`
