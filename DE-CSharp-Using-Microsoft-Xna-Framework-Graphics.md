[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics)

# `using Microsoft.Xna.Framework.Graphics;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Grafikgeräte, Texturen, Effekte, Kameraprojektion und Zeichenaufrufe.

Beispieltyp `Viewport`.

## Wann verwenden

Beschreibe den sichtbaren Bereich eines Overlays und berechne sein Seitenverhältnis.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Graphics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Renderer.dll`, `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
