[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector)

# `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Compact representations for vertex and pixel components.

Representative type `HalfVector2`.

## When to use it

Pack two floating-point values for an asset format that stores half precision, then unpack them during validation.

## Availability in the engine

- Explicit directive `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
