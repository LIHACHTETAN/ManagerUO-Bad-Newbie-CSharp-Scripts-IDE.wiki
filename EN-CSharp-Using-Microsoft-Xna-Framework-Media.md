[Українська](CSharp-Using-Microsoft-Xna-Framework-Media) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Media) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Media) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Media) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Media) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Media) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Media) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Media) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Media) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Media)

# `using Microsoft.Xna.Framework.Media;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Media playback and song or video state types.

Representative type `MediaState`.

## When to use it

Update an indicator according to playback state. The example models a paused item.

## Availability in the engine

- Explicit directive `using Microsoft.Xna.Framework.Media;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
