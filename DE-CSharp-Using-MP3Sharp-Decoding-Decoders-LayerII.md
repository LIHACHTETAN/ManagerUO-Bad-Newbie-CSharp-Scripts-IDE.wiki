[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII)

# `using MP3Sharp.Decoding.Decoders.LayerII;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält die Implementierung der MPEG-Layer-II-Teilbanddecodierung.

Beispieltyp `SubbandLayer2`.

## Wann verwenden

Prüfe `SubbandLayer2` mit einer MPEG-Layer-II-Testdatei, wenn du Bitzuweisung und Subbanddekodierung untersuchst.

## Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding.Decoders.LayerII;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

## Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

## Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
