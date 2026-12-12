[Українська](CSharp-Using-ClassicUO-Resources) · [Русский](RU-CSharp-Using-ClassicUO-Resources) · [English](EN-CSharp-Using-ClassicUO-Resources) · [Deutsch](DE-CSharp-Using-ClassicUO-Resources) · [Français](FR-CSharp-Using-ClassicUO-Resources) · [Italiano](IT-CSharp-Using-ClassicUO-Resources) · [Español](ES-CSharp-Using-ClassicUO-Resources) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Resources) · [日本語](JA-CSharp-Using-ClassicUO-Resources) · [한국어](KO-CSharp-Using-ClassicUO-Resources)

# `using ClassicUO.Resources;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Zugriff auf übersetzte Meldungen und Beschriftungen des Clients.

Beispieltyp `ResGeneral`.

## Wann verwenden

Lies beispielsweise die Rucksackbeschriftung gemäß der gewählten Ressourcenkultur.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Resources;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Resources;

System.Console.WriteLine(typeof(ResGeneral).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Resources;

Console.WriteLine(ResGeneral.Backpack);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
