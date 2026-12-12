[Українська](CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations-Schema)

# `using System.ComponentModel.DataAnnotations.Schema;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Metadata that maps model members to database schema names and columns.

Representative type `ColumnAttribute`.

## When to use it

Declare an existing column name in a relational model when the active mapper honors these attributes.

## Availability in the engine

- Explicit directive `using System.ComponentModel.DataAnnotations.Schema;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ComponentModel.Annotations.dll`
- Assembly forwards types to another DLL `System.ComponentModel.Annotations.dll`

## Quick example · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

## Related topics

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`
