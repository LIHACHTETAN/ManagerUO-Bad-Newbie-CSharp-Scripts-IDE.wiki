[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Exposes the SDL 2 native interface used by the rendering and input provider.

Representative type `SDL`.

## When to use it

Check the SDL 2 `SDL` binding when a graphical-client test must identify the native provider handling window and input calls.

## Availability in the engine

- Explicit directive `using SDL2;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
