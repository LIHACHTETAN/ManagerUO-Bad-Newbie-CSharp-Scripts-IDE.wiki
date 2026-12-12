[Українська](CSharp-Using-Microsoft-Xna-Framework-Media) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Media) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Media) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Media) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Media) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Media) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Media) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Media) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Media) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Media)

# `using Microsoft.Xna.Framework.Media;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Medienwiedergabe und Zustände von Audiodateien oder Videos.

Beispieltyp `MediaState`.

## Wann verwenden

Aktualisiere eine Anzeige anhand des Wiedergabestatus. Das Beispiel beschreibt eine Wiedergabepause.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Media;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
