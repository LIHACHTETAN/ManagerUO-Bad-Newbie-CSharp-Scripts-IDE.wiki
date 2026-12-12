[Українська](CSharp-Using-ClassicUO-Game-Managers) · [Русский](RU-CSharp-Using-ClassicUO-Game-Managers) · [English](EN-CSharp-Using-ClassicUO-Game-Managers) · [Deutsch](DE-CSharp-Using-ClassicUO-Game-Managers) · [Français](FR-CSharp-Using-ClassicUO-Game-Managers) · [Italiano](IT-CSharp-Using-ClassicUO-Game-Managers) · [Español](ES-CSharp-Using-ClassicUO-Game-Managers) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game-Managers) · [日本語](JA-CSharp-Using-ClassicUO-Game-Managers) · [한국어](KO-CSharp-Using-ClassicUO-Game-Managers)

# `using ClassicUO.Game.Managers;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Clientverwaltung für die Auswahlhistorie der Spielfiguren.

Beispieltyp `LastCharacterInfo`.

## Wann verwenden

Erzeuge einen Eintrag für die letzte Spielfigur in Testdaten.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Game.Managers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
