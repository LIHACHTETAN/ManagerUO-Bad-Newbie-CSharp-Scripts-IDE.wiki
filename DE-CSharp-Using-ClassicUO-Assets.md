[Українська](CSharp-Using-ClassicUO-Assets) · [Русский](RU-CSharp-Using-ClassicUO-Assets) · [English](EN-CSharp-Using-ClassicUO-Assets) · [Deutsch](DE-CSharp-Using-ClassicUO-Assets) · [Français](FR-CSharp-Using-ClassicUO-Assets) · [Italiano](IT-CSharp-Using-ClassicUO-Assets) · [Español](ES-CSharp-Using-ClassicUO-Assets) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Assets) · [日本語](JA-CSharp-Using-ClassicUO-Assets) · [한국어](KO-CSharp-Using-ClassicUO-Assets)

# `using ClassicUO.Assets;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Lader für Spielgrafiken, Animationen, Karten, Paletten und Kacheldaten.

Beispieltyp `TileFlag`.

## Wann verwenden

Untersuche Kacheleigenschaften mit TileFlag in einem Werkzeug für Clientressourcen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Assets;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Assets.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
