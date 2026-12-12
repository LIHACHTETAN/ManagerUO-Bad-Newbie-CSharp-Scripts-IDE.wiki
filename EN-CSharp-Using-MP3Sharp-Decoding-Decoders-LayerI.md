[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI)

# `using MP3Sharp.Decoding.Decoders.LayerI;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Holds the MPEG Layer I subband decoding implementation.

Representative type `SubbandLayer1`.

## When to use it

Inspect `SubbandLayer1` against an MPEG Layer I fixture when a decoding defect concerns that layer's subband processing.

## Availability in the engine

- Explicit directive `using MP3Sharp.Decoding.Decoders.LayerI;`
- Graphical client, Background session, Offline editor
- Assemblies `MP3Sharp.dll`

## Quick example · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

## Related topics

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
