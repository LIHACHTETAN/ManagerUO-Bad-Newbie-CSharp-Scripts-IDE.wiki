[Українська](CSharp-Using-System-Configuration-Assemblies) · [Русский](RU-CSharp-Using-System-Configuration-Assemblies) · [English](EN-CSharp-Using-System-Configuration-Assemblies) · [Deutsch](DE-CSharp-Using-System-Configuration-Assemblies) · [Français](FR-CSharp-Using-System-Configuration-Assemblies) · [Italiano](IT-CSharp-Using-System-Configuration-Assemblies) · [Español](ES-CSharp-Using-System-Configuration-Assemblies) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Assemblies) · [日本語](JA-CSharp-Using-System-Configuration-Assemblies) · [한국어](KO-CSharp-Using-System-Configuration-Assemblies)

# `using System.Configuration.Assemblies;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Legacy assembly hash and compatibility identifiers.

Representative type `AssemblyHashAlgorithm`.

## When to use it

Inspect names recorded in historical assembly metadata while auditing an old package.

## Availability in the engine

- Explicit directive `using System.Configuration.Assemblies;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

## Related topics

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`
