[Українська](CSharp-Using-ClassicUO-Renderer-Sounds) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Sounds) · [English](EN-CSharp-Using-ClassicUO-Renderer-Sounds) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Sounds) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Sounds) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Sounds) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Sounds) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Sounds) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Sounds) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Sounds)

# `using ClassicUO.Renderer.Sounds;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Zugriff auf Klangressourcen des Clients.

Beispieltyp `Sound`.

## Wann verwenden

Suche einen geladenen Effekt nach ID vor der Wiedergabe.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Renderer.Sounds;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
