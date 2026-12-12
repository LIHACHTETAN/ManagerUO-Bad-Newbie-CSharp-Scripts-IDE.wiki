[Українська](CSharp-Using-ClassicUO-Renderer-Gumps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Gumps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Gumps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Gumps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Gumps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Gumps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Gumps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Gumps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Gumps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Gumps)

# `using ClassicUO.Renderer.Gumps;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Render-side graphics for gump panels and widgets.

Representative type `Gump`.

## When to use it

In the client renderer, read the gump sprite width for layout. An initialized atlas is needed for a real picture. The null fixture prints zero.

## Availability in the engine

- Explicit directive `using ClassicUO.Renderer.Gumps;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Renderer.dll`

## Quick example · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
