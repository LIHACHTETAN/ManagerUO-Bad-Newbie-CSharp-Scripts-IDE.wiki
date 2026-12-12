[Українська](CSharp-Using-System-Data-SqlClient) · [Русский](RU-CSharp-Using-System-Data-SqlClient) · [English](EN-CSharp-Using-System-Data-SqlClient) · [Deutsch](DE-CSharp-Using-System-Data-SqlClient) · [Français](FR-CSharp-Using-System-Data-SqlClient) · [Italiano](IT-CSharp-Using-System-Data-SqlClient) · [Español](ES-CSharp-Using-System-Data-SqlClient) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlClient) · [日本語](JA-CSharp-Using-System-Data-SqlClient) · [한국어](KO-CSharp-Using-System-Data-SqlClient)

# `using System.Data.SqlClient;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

舊式 SQL Server ADO.NET 提供者。

代表型別 `SqlConnectionStringBuilder`.

## 何時使用

維護既有 System.Data.SqlClient 專案時，可用連線字串建構工具驗證提供者專屬的選項名稱。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Data.SqlClient;`
- 組件 `System.Data.SqlClient.dll`
- 組件將型別轉送到另一個 DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

## 相關主題

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`
