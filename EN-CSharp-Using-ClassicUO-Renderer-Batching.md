[Українська](CSharp-Using-ClassicUO-Renderer-Batching) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Batching) · [English](EN-CSharp-Using-ClassicUO-Renderer-Batching) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Batching) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Batching) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Batching) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Batching) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Batching) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Batching) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Batching)

# `using ClassicUO.Renderer.Batching;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Graphics commands grouped for submission to the rendering backend.

Representative type `BatchCommand`.

## When to use it

Check the command stride when inspecting a graphics submission. A native pointer is only meaningful within the live renderer.

## Availability in the engine

- Explicit directive `using ClassicUO.Renderer.Batching;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Renderer.dll`

## Quick example · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
