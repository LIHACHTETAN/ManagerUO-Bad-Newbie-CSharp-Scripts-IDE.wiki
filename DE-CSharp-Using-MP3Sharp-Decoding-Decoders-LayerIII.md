[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definiert Metadaten zu Granulen und Skalierungsfaktoren in MPEG Layer III.

Beispieltyp `GranuleInfo`.

## Wann verwenden

Nutze `GranuleInfo`, um bei der MPEG-Layer-III-Diagnose Granulen-Metadaten eines bestimmten Frames und Kanals zu vergleichen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `MP3Sharp.dll`

## Kurzes Beispiel · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## Verwandte Themen

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
