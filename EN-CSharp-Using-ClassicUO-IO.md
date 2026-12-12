[Українська](CSharp-Using-ClassicUO-IO) · [Русский](RU-CSharp-Using-ClassicUO-IO) · [English](EN-CSharp-Using-ClassicUO-IO) · [Deutsch](DE-CSharp-Using-ClassicUO-IO) · [Français](FR-CSharp-Using-ClassicUO-IO) · [Italiano](IT-CSharp-Using-ClassicUO-IO) · [Español](ES-CSharp-Using-ClassicUO-IO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO) · [日本語](JA-CSharp-Using-ClassicUO-IO) · [한국어](KO-CSharp-Using-ClassicUO-IO)

# `using ClassicUO.IO;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Bounded byte readers and writers and structures for game archives.

Representative type `StackDataReader`.

## When to use it

Decode a known binary layout. Select the documented byte order for each field.

## Availability in the engine

- Explicit directive `using ClassicUO.IO;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.IO.dll`

## Quick example · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
