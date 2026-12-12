[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Plays WAV sounds and Windows system sound cues.

Representative type `SoundPlayer`.

## When to use it

Set `SoundPlayer.SoundLocation` for a short Windows WAV notification whose playback is triggered separately by the application.

## Availability in the engine

- Additional assembly reference required `using System.Media;`
- Assemblies `System.Windows.Extensions.dll`
- Assembly forwards types to another DLL `System.Windows.Extensions.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## Related topics

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
