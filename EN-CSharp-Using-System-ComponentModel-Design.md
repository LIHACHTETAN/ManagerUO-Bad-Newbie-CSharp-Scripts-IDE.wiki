[Українська](CSharp-Using-System-ComponentModel-Design) · [Русский](RU-CSharp-Using-System-ComponentModel-Design) · [English](EN-CSharp-Using-System-ComponentModel-Design) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design) · [Français](FR-CSharp-Using-System-ComponentModel-Design) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design) · [Español](ES-CSharp-Using-System-ComponentModel-Design) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design) · [日本語](JA-CSharp-Using-System-ComponentModel-Design) · [한국어](KO-CSharp-Using-System-ComponentModel-Design)

# `using System.ComponentModel.Design;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Services and discovery hooks used by component designers.

Representative type `ServiceContainer`.

## When to use it

Provide a design-time helper through a service container that can be disposed with the editor.

## Availability in the engine

- Explicit directive `using System.ComponentModel.Design;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ComponentModel.TypeConverter.dll`
- Assembly forwards types to another DLL `System.ComponentModel.TypeConverter.dll`

## Quick example · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

## Related topics

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`
