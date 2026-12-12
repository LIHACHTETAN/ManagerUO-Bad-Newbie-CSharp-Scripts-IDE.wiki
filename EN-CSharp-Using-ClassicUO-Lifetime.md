[Українська](CSharp-Using-ClassicUO-Lifetime) · [Русский](RU-CSharp-Using-ClassicUO-Lifetime) · [English](EN-CSharp-Using-ClassicUO-Lifetime) · [Deutsch](DE-CSharp-Using-ClassicUO-Lifetime) · [Français](FR-CSharp-Using-ClassicUO-Lifetime) · [Italiano](IT-CSharp-Using-ClassicUO-Lifetime) · [Español](ES-CSharp-Using-ClassicUO-Lifetime) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Lifetime) · [日本語](JA-CSharp-Using-ClassicUO-Lifetime) · [한국어](KO-CSharp-Using-ClassicUO-Lifetime)

# `using ClassicUO.Lifetime;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Ownership and lifetime helpers for the shared editor runtime.

Representative type `SharedRuntimeLifetime`.

## When to use it

Check whether two catalog identifiers refer to the same editor owner. The comparison performs no editor control.

## Availability in the engine

- Explicit directive `using ClassicUO.Lifetime;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.CSharp.dll`

## Quick example · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
