[Українська](CSharp-Using-Microsoft-Xna-Framework-Audio) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Audio) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Audio) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Audio) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Audio) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Audio)

# `using Microsoft.Xna.Framework.Audio;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Sound effects, streaming audio and audio channel definitions in FNA.

Representative type `AudioChannels`.

## When to use it

Record the expected channel layout when preparing audio metadata.

## Availability in the engine

- Explicit directive `using Microsoft.Xna.Framework.Audio;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
