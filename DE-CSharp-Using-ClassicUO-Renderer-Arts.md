[Українська](CSharp-Using-ClassicUO-Renderer-Arts) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Arts) · [English](EN-CSharp-Using-ClassicUO-Renderer-Arts) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Arts) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Arts) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Arts) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Arts) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Arts) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Arts) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Arts)

# `using ClassicUO.Renderer.Arts;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Grafiken für Weltobjekte und Gelände im Renderer.

Beispieltyp `Art`.

## Wann verwenden

Frage einen initialisierten Atlas nach einem Objekt-Sprite ab. Die Offlineprobe verwendet null.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Arts;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
