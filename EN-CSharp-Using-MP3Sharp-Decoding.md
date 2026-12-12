[Українська](CSharp-Using-MP3Sharp-Decoding) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding) · [English](EN-CSharp-Using-MP3Sharp-Decoding) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding) · [Français](FR-CSharp-Using-MP3Sharp-Decoding) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding) · [Español](ES-CSharp-Using-MP3Sharp-Decoding) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding)

# `using MP3Sharp.Decoding;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains the MP3 bitstream reader, decoder and frame metadata.

Representative type `Decoder`.

## When to use it

Exercise `Decoder` when narrowing down a read or decode issue to a known MP3 frame.

## Availability in the engine

- Explicit directive `using MP3Sharp.Decoding;`
- Graphical client, Background session, Offline editor
- Assemblies `MP3Sharp.dll`

## Quick example · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

## Related topics

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
