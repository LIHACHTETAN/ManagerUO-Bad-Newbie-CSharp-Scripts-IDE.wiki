[Українська](CSharp-Using-System-Drawing-Configuration) · [Русский](RU-CSharp-Using-System-Drawing-Configuration) · [English](EN-CSharp-Using-System-Drawing-Configuration) · [Deutsch](DE-CSharp-Using-System-Drawing-Configuration) · [Français](FR-CSharp-Using-System-Drawing-Configuration) · [Italiano](IT-CSharp-Using-System-Drawing-Configuration) · [Español](ES-CSharp-Using-System-Drawing-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Configuration) · [日本語](JA-CSharp-Using-System-Drawing-Configuration) · [한국어](KO-CSharp-Using-System-Drawing-Configuration)

# `using System.Drawing.Configuration;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Legacy configuration metadata related to System.Drawing.

Representative type `SystemDrawingSection`.

## When to use it

Identify old drawing settings when porting a .NET Framework application. Check the reference required by the target runtime.

## Availability in the engine

- Additional assembly reference required `using System.Drawing.Configuration;`
- Assemblies `System.Configuration.ConfigurationManager.dll`
- Assembly forwards types to another DLL `System.Configuration.ConfigurationManager.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

## Related topics

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`
