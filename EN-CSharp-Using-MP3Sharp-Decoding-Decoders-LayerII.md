[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII)

# `using MP3Sharp.Decoding.Decoders.LayerII;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Holds the MPEG Layer II subband decoding implementation.

Representative type `SubbandLayer2`.

## When to use it

Use an MPEG Layer II fixture to inspect `SubbandLayer2` when debugging bit allocation and subband decoding for that layer.

## Availability in the engine

- Explicit directive `using MP3Sharp.Decoding.Decoders.LayerII;`
- Graphical client, Background session, Offline editor
- Assemblies `MP3Sharp.dll`

## Quick example · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

## Related topics

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
