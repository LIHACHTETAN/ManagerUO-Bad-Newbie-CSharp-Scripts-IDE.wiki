[Українська](CSharp-Using-System-ComponentModel-DataAnnotations) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations)

# `using System.ComponentModel.DataAnnotations;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Declarative validation and display metadata.

Representative type `RangeAttribute`.

## When to use it

Check a numeric option at a settings boundary before applying it.

## Availability in the engine

- Explicit directive `using System.ComponentModel.DataAnnotations;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ComponentModel.Annotations.dll`
- Assembly forwards types to another DLL `System.ComponentModel.Annotations.dll`

## Quick example · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

## Related topics

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`
