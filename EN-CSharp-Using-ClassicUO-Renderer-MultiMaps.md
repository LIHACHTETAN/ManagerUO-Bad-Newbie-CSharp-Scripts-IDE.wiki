[Українська](CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-MultiMaps)

# `using ClassicUO.Renderer.MultiMaps;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Render-side multi-map assets for the extended map display.

Representative type `MultiMap`.

## When to use it

In a renderer extension, request one map preview and dispose its newly returned texture after use. An initialized map and graphics device provide the pixels.

## Availability in the engine

- Explicit directive `using ClassicUO.Renderer.MultiMaps;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Renderer.dll`

## Quick example · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Renderer.MultiMaps;

static int PreviewWidth(MultiMap? atlas)
{
    if (atlas is null) return 0;
    var image = atlas.GetMap(0, 128, 128, 0, 0, 128, 128);
    using var texture = image.Texture;
    return texture?.Width ?? 0;
}

Console.WriteLine(PreviewWidth(null));
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
