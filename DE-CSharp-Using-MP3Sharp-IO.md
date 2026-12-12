[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält Hilfsfunktionen für RIFF/WAV-Daten und gepufferte Audioausgabe.

Beispieltyp `WaveFile`.

## Wann verwenden

Verwende `WaveFile`, wenn ein Decoder-Test PCM-Daten zum Anhören oder Vergleichen als RIFF/WAV speichern soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.IO;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

## Kurzes Beispiel · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
