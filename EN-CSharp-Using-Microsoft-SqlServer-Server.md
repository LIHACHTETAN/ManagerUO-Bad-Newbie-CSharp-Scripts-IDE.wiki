[Українська](CSharp-Using-Microsoft-SqlServer-Server) · [Русский](RU-CSharp-Using-Microsoft-SqlServer-Server) · [English](EN-CSharp-Using-Microsoft-SqlServer-Server) · [Deutsch](DE-CSharp-Using-Microsoft-SqlServer-Server) · [Français](FR-CSharp-Using-Microsoft-SqlServer-Server) · [Italiano](IT-CSharp-Using-Microsoft-SqlServer-Server) · [Español](ES-CSharp-Using-Microsoft-SqlServer-Server) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-SqlServer-Server) · [日本語](JA-CSharp-Using-Microsoft-SqlServer-Server) · [한국어](KO-CSharp-Using-Microsoft-SqlServer-Server)

# `using Microsoft.SqlServer.Server;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Legacy SQL Server record, metadata and user-defined type helpers.

Representative type `SqlMetaData`.

## When to use it

Model the schema of a table-valued parameter in an existing System.Data.SqlClient project. Check the provider package separately.

## Availability in the engine

- Additional assembly reference required `using Microsoft.SqlServer.Server;`
- Assemblies `System.Data.SqlClient.dll`
- Assembly forwards types to another DLL `System.Data.SqlClient.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

## Related topics

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`
