[Українська](CSharp-Using-Microsoft-Xna-Framework-Content) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Content) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Content) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Content) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Content) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Content) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Content) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Content) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Content) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Content)

# `using Microsoft.Xna.Framework.Content;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Content loading and serializer metadata for compiled XNA/FNA assets.

Representative type `ContentSerializerAttribute`.

## When to use it

Inspect serializer options in a content model before starting the graphics or audio runtime.

## Availability in the engine

- Explicit directive `using Microsoft.Xna.Framework.Content;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
