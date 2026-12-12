[Українська](CSharp-Using-ClassicUO-Renderer-Lights) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Lights) · [English](EN-CSharp-Using-ClassicUO-Renderer-Lights) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Lights) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Lights) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Lights) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Lights) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Lights) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Lights) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Lights)

# `using ClassicUO.Renderer.Lights;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Texturen für die Beleuchtung der Spielwelt.

Beispieltyp `Light`.

## Wann verwenden

Prüfe vor einem Lichteffekt, ob ein Lichteintrag im initialisierten Atlas verfügbar ist.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Lights;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
