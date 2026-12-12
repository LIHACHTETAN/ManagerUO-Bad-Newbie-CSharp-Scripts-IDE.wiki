[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt die native SDL-3-Schnittstelle für eine unterstützte Grafik- und Eingabekomponente bereit.

Beispieltyp `SDL`.

## Wann verwenden

Prüfe die `SDL`-Bindung von SDL 3 bei der Validierung des konfigurierten Providers und der nativen Bibliothekskompatibilität.

## Verfügbarkeit in der Engine

- Explizite Direktive `using SDL3;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
