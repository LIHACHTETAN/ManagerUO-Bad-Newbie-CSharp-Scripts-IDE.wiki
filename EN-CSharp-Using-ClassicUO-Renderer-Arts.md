[Українська](CSharp-Using-ClassicUO-Renderer-Arts) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Arts) · [English](EN-CSharp-Using-ClassicUO-Renderer-Arts) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Arts) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Arts) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Arts) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Arts) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Arts) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Arts) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Arts)

# `using ClassicUO.Renderer.Arts;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Render-side art access for world objects and terrain.

Representative type `Art`.

## When to use it

In the renderer, query the initialized art atlas before drawing an object graphic. The null fixture prints False offline.

## Availability in the engine

- Explicit directive `using ClassicUO.Renderer.Arts;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Renderer.dll`

## Quick example · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
