[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Reusable string and conversion functions shared with Visual Basic.

Representative type `Strings`.

## When to use it

Match the behavior of a ported Visual Basic routine that extracts the trailing characters of an identifier.

## Availability in the engine

- Explicit directive `using Microsoft.VisualBasic;`
- Graphical client, Background session, Offline editor
- Assemblies `Microsoft.VisualBasic.Core.dll`
- Assembly forwards types to another DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## Quick example · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## Related topics

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
