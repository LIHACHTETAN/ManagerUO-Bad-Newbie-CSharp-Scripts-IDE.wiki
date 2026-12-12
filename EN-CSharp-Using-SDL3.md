[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Exposes the SDL 3 native interface for a supported graphics and input provider.

Representative type `SDL`.

## When to use it

Check the SDL 3 `SDL` binding when validating the client's SDL 3 provider configuration and native library compatibility.

## Availability in the engine

- Explicit directive `using SDL3;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
