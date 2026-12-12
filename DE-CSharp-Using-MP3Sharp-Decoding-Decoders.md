[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders)

# `using MP3Sharp.Decoding.Decoders;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definiert die Decoder-Schnittstelle und die Implementierungen für einzelne MPEG-Schichten.

Beispieltyp `IFrameDecoder`.

## Wann verwenden

Prüfe die `IFrameDecoder`-Implementierung, um den Decoder für einen bestimmten MPEG-Layer zu ermitteln.

## Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding.Decoders;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

## Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

## Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
