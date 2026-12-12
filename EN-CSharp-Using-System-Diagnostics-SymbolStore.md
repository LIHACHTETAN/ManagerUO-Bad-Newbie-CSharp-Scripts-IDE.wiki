[Українська](CSharp-Using-System-Diagnostics-SymbolStore) · [Русский](RU-CSharp-Using-System-Diagnostics-SymbolStore) · [English](EN-CSharp-Using-System-Diagnostics-SymbolStore) · [Deutsch](DE-CSharp-Using-System-Diagnostics-SymbolStore) · [Français](FR-CSharp-Using-System-Diagnostics-SymbolStore) · [Italiano](IT-CSharp-Using-System-Diagnostics-SymbolStore) · [Español](ES-CSharp-Using-System-Diagnostics-SymbolStore) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-SymbolStore) · [日本語](JA-CSharp-Using-System-Diagnostics-SymbolStore) · [한국어](KO-CSharp-Using-System-Diagnostics-SymbolStore)

# `using System.Diagnostics.SymbolStore;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contracts and token types for debug symbol stores.

Representative type `SymbolToken`.

## When to use it

Pass or inspect a metadata symbol token in legacy symbol-processing code.

## Availability in the engine

- Explicit directive `using System.Diagnostics.SymbolStore;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

## Related topics

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`
