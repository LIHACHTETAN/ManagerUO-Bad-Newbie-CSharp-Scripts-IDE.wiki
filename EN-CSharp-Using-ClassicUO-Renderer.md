[Українська](CSharp-Using-ClassicUO-Renderer) · [Русский](RU-CSharp-Using-ClassicUO-Renderer) · [English](EN-CSharp-Using-ClassicUO-Renderer) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer) · [Français](FR-CSharp-Using-ClassicUO-Renderer) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer) · [Español](ES-CSharp-Using-ClassicUO-Renderer) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer) · [日本語](JA-CSharp-Using-ClassicUO-Renderer) · [한국어](KO-CSharp-Using-ClassicUO-Renderer)

# `using ClassicUO.Renderer;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Core render objects such as sprite descriptors, texture atlases and rendering helpers.

Representative type `SpriteInfo`.

## When to use it

Check whether a sprite descriptor has a texture before trying to draw it.

## Availability in the engine

- Explicit directive `using ClassicUO.Renderer;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Renderer.dll`

## Quick example · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
