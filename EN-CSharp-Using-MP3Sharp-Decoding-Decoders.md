[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders)

# `using MP3Sharp.Decoding.Decoders;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Defines the decoder interface and layer-specific implementations.

Representative type `IFrameDecoder`.

## When to use it

Check the `IFrameDecoder` implementation when diagnostics need to identify which decoder handles a given MPEG layer.

## Availability in the engine

- Explicit directive `using MP3Sharp.Decoding.Decoders;`
- Graphical client, Background session, Offline editor
- Assemblies `MP3Sharp.dll`

## Quick example · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

## Related topics

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
