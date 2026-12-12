[Українська](CSharp-Using-System-Data-SqlClient) · [Русский](RU-CSharp-Using-System-Data-SqlClient) · [English](EN-CSharp-Using-System-Data-SqlClient) · [Deutsch](DE-CSharp-Using-System-Data-SqlClient) · [Français](FR-CSharp-Using-System-Data-SqlClient) · [Italiano](IT-CSharp-Using-System-Data-SqlClient) · [Español](ES-CSharp-Using-System-Data-SqlClient) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlClient) · [日本語](JA-CSharp-Using-System-Data-SqlClient) · [한국어](KO-CSharp-Using-System-Data-SqlClient)

# `using System.Data.SqlClient;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

The legacy ADO.NET provider for SQL Server.

Representative type `SqlConnectionStringBuilder`.

## When to use it

Maintain a project that already uses System.Data.SqlClient. Use the builder to validate provider-specific option names.

## Availability in the engine

- Additional assembly reference required `using System.Data.SqlClient;`
- Assemblies `System.Data.SqlClient.dll`
- Assembly forwards types to another DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

## Related topics

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`
