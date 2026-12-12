[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains compatibility enums from legacy formatter APIs.

Representative type `TypeFilterLevel`.

## When to use it

Interpret `TypeFilterLevel` as old formatter configuration when reviewing the migration of legacy data.

## Availability in the engine

- Explicit directive `using System.Runtime.Serialization.Formatters;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Runtime.Serialization.Formatters.dll`
- Assembly forwards types to another DLL `System.Runtime.Serialization.Formatters.dll`

## Quick example · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Related topics

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
