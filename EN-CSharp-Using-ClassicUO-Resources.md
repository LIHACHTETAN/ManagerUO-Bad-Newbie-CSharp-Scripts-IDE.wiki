[Українська](CSharp-Using-ClassicUO-Resources) · [Русский](RU-CSharp-Using-ClassicUO-Resources) · [English](EN-CSharp-Using-ClassicUO-Resources) · [Deutsch](DE-CSharp-Using-ClassicUO-Resources) · [Français](FR-CSharp-Using-ClassicUO-Resources) · [Italiano](IT-CSharp-Using-ClassicUO-Resources) · [Español](ES-CSharp-Using-ClassicUO-Resources) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Resources) · [日本語](JA-CSharp-Using-ClassicUO-Resources) · [한국어](KO-CSharp-Using-ClassicUO-Resources)

# `using ClassicUO.Resources;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Resource lookup wrappers for localized client UI and messages.

Representative type `ResGeneral`.

## When to use it

Retrieve a client label under the active resource culture.

## Availability in the engine

- Explicit directive `using ClassicUO.Resources;`
- Graphical client, Background session, Offline editor
- Assemblies `cuo.dll`

## Quick example · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
