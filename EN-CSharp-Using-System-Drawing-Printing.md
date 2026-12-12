[Українська](CSharp-Using-System-Drawing-Printing) · [Русский](RU-CSharp-Using-System-Drawing-Printing) · [English](EN-CSharp-Using-System-Drawing-Printing) · [Deutsch](DE-CSharp-Using-System-Drawing-Printing) · [Français](FR-CSharp-Using-System-Drawing-Printing) · [Italiano](IT-CSharp-Using-System-Drawing-Printing) · [Español](ES-CSharp-Using-System-Drawing-Printing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Printing) · [日本語](JA-CSharp-Using-System-Drawing-Printing) · [한국어](KO-CSharp-Using-System-Drawing-Printing)

# `using System.Drawing.Printing;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Windows page layout, print settings and print job types.

Representative type `Duplex`.

## When to use it

Represent a binding direction or one-sided printing option before opening a printer.

## Availability in the engine

- Additional assembly reference required `using System.Drawing.Printing;`
- Assemblies `System.Drawing.Common.dll`
- Assembly forwards types to another DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

## Related topics

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`
