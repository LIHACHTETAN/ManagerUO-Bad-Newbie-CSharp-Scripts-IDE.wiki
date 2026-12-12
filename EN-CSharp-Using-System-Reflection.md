[Українська](CSharp-Using-System-Reflection) · [Русский](RU-CSharp-Using-System-Reflection) · [English](EN-CSharp-Using-System-Reflection) · [Deutsch](DE-CSharp-Using-System-Reflection) · [Français](FR-CSharp-Using-System-Reflection) · [Italiano](IT-CSharp-Using-System-Reflection) · [Español](ES-CSharp-Using-System-Reflection) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection) · [日本語](JA-CSharp-Using-System-Reflection) · [한국어](KO-CSharp-Using-System-Reflection)

# `using System.Reflection;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Inspects CLR types, attributes, constructors and members.

Representative type `BindingFlags`.

## When to use it

Use `GetProperty` with explicit `BindingFlags` when diagnostics need to find a property on a runtime-known type, and handle a missing match.

## Availability in the engine

- Explicit directive `using System.Reflection;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- Assembly forwards types to another DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

## Related topics

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
