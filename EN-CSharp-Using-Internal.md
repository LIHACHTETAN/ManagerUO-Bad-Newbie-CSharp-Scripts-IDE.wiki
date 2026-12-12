[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains implementation-facing CLR console facilities.

Representative type `Internal.Console`.

## When to use it

Inspect the assembly declaring `Internal.Console` when tracing CLR dependencies. Application console output normally uses `System.Console`.

## Availability in the engine

- Explicit directive `using Internal;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## Related topics

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
