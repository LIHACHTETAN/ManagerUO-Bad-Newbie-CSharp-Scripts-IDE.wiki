[Українська](CSharp-Using-Microsoft-Xna-Framework-Design) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Design) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Design) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Design) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Design) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Design) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Design) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Design) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Design) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Design)

# `using Microsoft.Xna.Framework.Design;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Converters for FNA math and design-time values.

Representative type `Vector2Converter`.

## When to use it

Convert or inspect a vector in an editor property grid that supports TypeConverter.

## Availability in the engine

- Explicit directive `using Microsoft.Xna.Framework.Design;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
