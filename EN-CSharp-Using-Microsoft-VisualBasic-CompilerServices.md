[Українська](CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [English](EN-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-CompilerServices)

# `using Microsoft.VisualBasic.CompilerServices;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Helpers that implement Visual Basic compiler semantics at runtime.

Representative type `Conversions`.

## When to use it

Use in a compatibility adapter that must match a legacy Visual Basic conversion rule.

## Availability in the engine

- Explicit directive `using Microsoft.VisualBasic.CompilerServices;`
- Graphical client, Background session, Offline editor
- Assemblies `Microsoft.VisualBasic.Core.dll`
- Assembly forwards types to another DLL `Microsoft.VisualBasic.Core.dll`

## Quick example · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

## Related topics

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`
