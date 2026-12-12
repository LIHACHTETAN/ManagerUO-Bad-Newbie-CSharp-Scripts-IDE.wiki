[Українська](CSharp-Using-System-Globalization) · [Русский](RU-CSharp-Using-System-Globalization) · [English](EN-CSharp-Using-System-Globalization) · [Deutsch](DE-CSharp-Using-System-Globalization) · [Français](FR-CSharp-Using-System-Globalization) · [Italiano](IT-CSharp-Using-System-Globalization) · [Español](ES-CSharp-Using-System-Globalization) · [繁體中文](ZH-TW-CSharp-Using-System-Globalization) · [日本語](JA-CSharp-Using-System-Globalization) · [한국어](KO-CSharp-Using-System-Globalization)

# `using System.Globalization;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Culture, number and calendar rules for parsing and formatting.

Representative type `CultureInfo`.

## When to use it

Use invariant culture in machine-readable records and an explicit local culture for display.

## Availability in the engine

- Explicit directive `using System.Globalization;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Globalization;

System.Console.WriteLine(typeof(CultureInfo).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Globalization;

decimal amount = decimal.Parse("42.5", CultureInfo.InvariantCulture);
Console.WriteLine(amount.ToString("0.00", CultureInfo.InvariantCulture));
```

## Related topics

- [Microsoft Learn · System.Globalization](https://learn.microsoft.com/dotnet/api/system.globalization?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.globalization?view=net-10.0`
