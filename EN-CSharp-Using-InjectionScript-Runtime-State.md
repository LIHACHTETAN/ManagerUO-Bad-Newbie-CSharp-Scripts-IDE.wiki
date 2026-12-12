[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains script runtime state, named lists and saved equipment sets.

Representative type `InjectionRuntimeState`.

## When to use it

Inspect `InjectionRuntimeState` in engine tests that track the lifetime of a script's named lists or saved equipment sets.

## Availability in the engine

- Explicit directive `using InjectionScript.Runtime.State;`
- Graphical client, Background session, Offline editor
- Assemblies `InjectionScript.dll`

## Quick example · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
