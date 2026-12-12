[Українська](CSharp-Using-System-Drawing-Design) · [Русский](RU-CSharp-Using-System-Drawing-Design) · [English](EN-CSharp-Using-System-Drawing-Design) · [Deutsch](DE-CSharp-Using-System-Drawing-Design) · [Français](FR-CSharp-Using-System-Drawing-Design) · [Italiano](IT-CSharp-Using-System-Drawing-Design) · [Español](ES-CSharp-Using-System-Drawing-Design) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Design) · [日本語](JA-CSharp-Using-System-Drawing-Design) · [한국어](KO-CSharp-Using-System-Drawing-Design)

# `using System.Drawing.Design;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Design-time graphics editors and tool-category types.

Representative type `CategoryNameCollection`.

## When to use it

Reference a graphics category type when maintaining a Windows design host.

## Availability in the engine

- Additional assembly reference required `using System.Drawing.Design;`
- Assemblies `System.Drawing.Common.dll`
- Assembly forwards types to another DLL `System.Drawing.Common.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

## Related topics

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`
