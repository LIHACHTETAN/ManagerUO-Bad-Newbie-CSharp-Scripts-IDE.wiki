[Українська](CSharp-Using-System-Diagnostics-Contracts) · [Русский](RU-CSharp-Using-System-Diagnostics-Contracts) · [English](EN-CSharp-Using-System-Diagnostics-Contracts) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Contracts) · [Français](FR-CSharp-Using-System-Diagnostics-Contracts) · [Italiano](IT-CSharp-Using-System-Diagnostics-Contracts) · [Español](ES-CSharp-Using-System-Diagnostics-Contracts) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Contracts) · [日本語](JA-CSharp-Using-System-Diagnostics-Contracts) · [한국어](KO-CSharp-Using-System-Diagnostics-Contracts)

# `using System.Diagnostics.Contracts;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Legacy Code Contracts annotations and failure categories.

Representative type `ContractFailureKind`.

## When to use it

Interpret failures from older code that uses preconditions, postconditions or invariants.

## Availability in the engine

- Explicit directive `using System.Diagnostics.Contracts;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

## Related topics

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`
