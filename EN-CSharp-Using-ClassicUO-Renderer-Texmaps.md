[Українська](CSharp-Using-ClassicUO-Renderer-Texmaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Texmaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Texmaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Texmaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Texmaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Texmaps)

# `using ClassicUO.Renderer.Texmaps;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Terrain texture mapping resources on the graphics side.

Representative type `Texmap`.

## When to use it

Check whether the initialized texture atlas can supply a terrain tile before drawing it.

## Availability in the engine

- Explicit directive `using ClassicUO.Renderer.Texmaps;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Renderer.dll`

## Quick example · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
