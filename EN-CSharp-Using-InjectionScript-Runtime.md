[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains Injection compatibility contracts for game calls, state and movement.

Representative type `FollowComparison`.

## When to use it

Use `FollowComparison` when implementing a `Follow` stop condition that compares height, distance or another value with a threshold.

## Availability in the engine

- Explicit directive `using InjectionScript.Runtime;`
- Graphical client, Background session, Offline editor
- Assemblies `InjectionScript.dll`

## Quick example · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
