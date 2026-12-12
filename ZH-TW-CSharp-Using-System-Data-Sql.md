[Українська](CSharp-Using-System-Data-Sql) · [Русский](RU-CSharp-Using-System-Data-Sql) · [English](EN-CSharp-Using-System-Data-Sql) · [Deutsch](DE-CSharp-Using-System-Data-Sql) · [Français](FR-CSharp-Using-System-Data-Sql) · [Italiano](IT-CSharp-Using-System-Data-Sql) · [Español](ES-CSharp-Using-System-Data-Sql) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Sql) · [日本語](JA-CSharp-Using-System-Data-Sql) · [한국어](KO-CSharp-Using-System-Data-Sql)

# `using System.Data.Sql;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

舊式 SQL 命令通知要求的中繼資料。

代表型別 `SqlNotificationRequest`.

## 何時使用

在既有 SQL Server 整合中，將通知要求附加至命令前先行檢查。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Data.Sql;`
- 組件 `System.Data.SqlClient.dll`
- 組件將型別轉送到另一個 DLL `System.Data.SqlClient.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

## 相關主題

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`
