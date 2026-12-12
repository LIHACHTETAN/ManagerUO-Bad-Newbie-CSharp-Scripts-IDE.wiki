[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Identifies the obsolete BinaryFormatter API for migration work.

Representative type `BinaryFormatter`.

## When to use it

Identify `BinaryFormatter` references when migrating a legacy format, then plan a supported replacement with an explicit schema.

The built-in BinaryFormatter serialization methods throw PlatformNotSupportedException on .NET 10.

## Availability in the engine

- Explicit directive `using System.Runtime.Serialization.Formatters.Binary;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Runtime.Serialization.Formatters.dll`
- Assembly forwards types to another DLL `System.Runtime.Serialization.Formatters.dll`

## Quick example · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## Related topics

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
