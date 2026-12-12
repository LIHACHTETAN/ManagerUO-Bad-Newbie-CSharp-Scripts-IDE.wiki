[Українська](CSharp-Using-ClassicUO-Renderer-Sounds) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Sounds) · [English](EN-CSharp-Using-ClassicUO-Renderer-Sounds) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Sounds) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Sounds) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Sounds) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Sounds) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Sounds) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Sounds) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Sounds)

# `using ClassicUO.Renderer.Sounds;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Integration between game rendering resources and the client's sound assets.

Representative type `Sound`.

## When to use it

Resolve an effect by ID before playing it. The offline fixture has no asset loader and prints False.

## Availability in the engine

- Explicit directive `using ClassicUO.Renderer.Sounds;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Renderer.dll`

## Quick example · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
