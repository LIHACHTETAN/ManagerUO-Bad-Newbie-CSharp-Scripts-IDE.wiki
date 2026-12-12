[Українська](CSharp-Using-System-Data-SqlTypes) · [Русский](RU-CSharp-Using-System-Data-SqlTypes) · [English](EN-CSharp-Using-System-Data-SqlTypes) · [Deutsch](DE-CSharp-Using-System-Data-SqlTypes) · [Français](FR-CSharp-Using-System-Data-SqlTypes) · [Italiano](IT-CSharp-Using-System-Data-SqlTypes) · [Español](ES-CSharp-Using-System-Data-SqlTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlTypes) · [日本語](JA-CSharp-Using-System-Data-SqlTypes) · [한국어](KO-CSharp-Using-System-Data-SqlTypes)

# `using System.Data.SqlTypes;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

SQL-compatible scalar types such as nullable integers and decimals.

Representative type `SqlInt32`.

## When to use it

Represent SQL NULL separately from a numeric zero while processing database results.

## Availability in the engine

- Explicit directive `using System.Data.SqlTypes;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Data.Common.dll`
- Assembly forwards types to another DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Quick example · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

## Related topics

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`
