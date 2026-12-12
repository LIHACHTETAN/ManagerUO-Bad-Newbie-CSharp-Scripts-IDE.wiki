[Українська](CSharp-Using-System-IO-Enumeration) · [Русский](RU-CSharp-Using-System-IO-Enumeration) · [English](EN-CSharp-Using-System-IO-Enumeration) · [Deutsch](DE-CSharp-Using-System-IO-Enumeration) · [Français](FR-CSharp-Using-System-IO-Enumeration) · [Italiano](IT-CSharp-Using-System-IO-Enumeration) · [Español](ES-CSharp-Using-System-IO-Enumeration) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Enumeration) · [日本語](JA-CSharp-Using-System-IO-Enumeration) · [한국어](KO-CSharp-Using-System-IO-Enumeration)

# `using System.IO.Enumeration;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Matches file names and supports custom directory enumeration.

Representative type `FileSystemName`.

## When to use it

Use `FileSystemName.MatchesSimpleExpression` to pick `.csx` names during a directory scan and choose case sensitivity according to your project's rules.

## Availability in the engine

- Explicit directive `using System.IO.Enumeration;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

## Related topics

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
