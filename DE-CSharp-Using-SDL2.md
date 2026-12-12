[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt die native SDL-2-Schnittstelle für die Grafik- und Eingabekomponente bereit.

Beispieltyp `SDL`.

## Wann verwenden

Prüfe die `SDL`-Bindung von SDL 2, wenn ein Grafikclient-Test den nativen Provider für Fenster und Eingabe ermitteln soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using SDL2;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
