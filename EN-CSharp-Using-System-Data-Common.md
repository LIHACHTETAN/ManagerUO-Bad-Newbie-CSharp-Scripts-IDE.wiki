[Українська](CSharp-Using-System-Data-Common) · [Русский](RU-CSharp-Using-System-Data-Common) · [English](EN-CSharp-Using-System-Data-Common) · [Deutsch](DE-CSharp-Using-System-Data-Common) · [Français](FR-CSharp-Using-System-Data-Common) · [Italiano](IT-CSharp-Using-System-Data-Common) · [Español](ES-CSharp-Using-System-Data-Common) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Common) · [日本語](JA-CSharp-Using-System-Data-Common) · [한국어](KO-CSharp-Using-System-Data-Common)

# `using System.Data.Common;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Provider-independent ADO.NET base classes and common helpers.

Representative type `DbConnectionStringBuilder`.

## When to use it

Build named connection options without relying on string concatenation. The snippet never opens a connection.

## Availability in the engine

- Explicit directive `using System.Data.Common;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Data.Common.dll`
- Assembly forwards types to another DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

## Related topics

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`
