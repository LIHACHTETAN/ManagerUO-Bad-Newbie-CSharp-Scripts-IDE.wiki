[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Names historic evidence objects used by .NET Framework trust policies.

Representative type `Evidence`.

## When to use it

Review `Evidence` when auditing a legacy Code Access Security policy that made decisions based on an assembly's provenance.

## Availability in the engine

- Explicit directive `using System.Security.Policy;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Security.AccessControl.dll`
- Assembly forwards types to another DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## Related topics

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
