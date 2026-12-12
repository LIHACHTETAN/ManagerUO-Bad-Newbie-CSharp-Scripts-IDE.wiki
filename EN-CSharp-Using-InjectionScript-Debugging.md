[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Represents debugger snapshots, observed calls and breakpoints.

Representative type `DebugVariableSnapshot`.

## When to use it

Use `DebugVariableSnapshot` in a debugger view that displays a variable's captured value at a breakpoint.

## Availability in the engine

- Explicit directive `using InjectionScript.Debugging;`
- Graphical client, Background session, Offline editor
- Assemblies `InjectionScript.dll`

## Quick example · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
