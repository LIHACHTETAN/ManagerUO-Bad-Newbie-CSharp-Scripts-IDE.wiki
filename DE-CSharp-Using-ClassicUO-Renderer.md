[Українська](CSharp-Using-ClassicUO-Renderer) · [Русский](RU-CSharp-Using-ClassicUO-Renderer) · [English](EN-CSharp-Using-ClassicUO-Renderer) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer) · [Français](FR-CSharp-Using-ClassicUO-Renderer) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer) · [Español](ES-CSharp-Using-ClassicUO-Renderer) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer) · [日本語](JA-CSharp-Using-ClassicUO-Renderer) · [한국어](KO-CSharp-Using-ClassicUO-Renderer)

# `using ClassicUO.Renderer;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Spritebeschreibungen, Texturatlanten und Helfer des Renderers.

Beispieltyp `SpriteInfo`.

## Wann verwenden

Prüfe vor dem Zeichnen, ob eine Spritebeschreibung eine Textur enthält.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
