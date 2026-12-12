[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

In-memory relational tables, datasets and data-related enums.

Representative type `DataTable`.

## When to use it

Collect tabular results while a tool prepares a report or export.

## Availability in the engine

- Explicit directive `using System.Data;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Data.Common.dll`
- Assembly forwards types to another DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Quick example · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## Related topics

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
