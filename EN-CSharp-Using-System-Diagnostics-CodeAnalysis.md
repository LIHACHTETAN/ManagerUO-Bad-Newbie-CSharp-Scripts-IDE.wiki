[Українська](CSharp-Using-System-Diagnostics-CodeAnalysis) · [Русский](RU-CSharp-Using-System-Diagnostics-CodeAnalysis) · [English](EN-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Deutsch](DE-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Français](FR-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Italiano](IT-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Español](ES-CSharp-Using-System-Diagnostics-CodeAnalysis) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-CodeAnalysis) · [日本語](JA-CSharp-Using-System-Diagnostics-CodeAnalysis) · [한국어](KO-CSharp-Using-System-Diagnostics-CodeAnalysis)

# `using System.Diagnostics.CodeAnalysis;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Attributes that communicate nullability and analysis rules to compilers and tooling.

Representative type `NotNullWhenAttribute`.

## When to use it

Tell nullable analysis that the output of a Try-style method is present when it returns true.

## Availability in the engine

- Explicit directive `using System.Diagnostics.CodeAnalysis;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Diagnostics.CodeAnalysis;

if (TryLabel(" Iron ", out var label)) Console.WriteLine(label.Length);

static bool TryLabel(string input, [NotNullWhen(true)] out string? value)
{
    value = string.IsNullOrWhiteSpace(input) ? null : input.Trim();
    return value is not null;
}
```

## Related topics

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`
