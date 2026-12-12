[Українська](CSharp-Using-ClassicUO-Renderer-Batching) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Batching) · [English](EN-CSharp-Using-ClassicUO-Renderer-Batching) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Batching) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Batching) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Batching) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Batching) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Batching) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Batching) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Batching)

# `using ClassicUO.Renderer.Batching;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Zu Paketen zusammengefasste Befehle für das Grafiksystem.

Beispieltyp `BatchCommand`.

## Wann verwenden

Prüfe die Befehlsgröße bei der Untersuchung eines Grafikpakets.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Batching;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
