[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Defines low-level plugin callbacks and interoperability data types in the client adapter.

Representative type `OnCastSpell`.

## When to use it

Check the `OnCastSpell` signature when a plugin adapter has to match its spell-cast callback to the client's version.

## Availability in the engine

- Explicit directive `using CUO_API;`
- Graphical client, Background session, Offline editor
- Assemblies `cuoapi.dll`

## Quick example · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
