[Українська](CSharp-Using-ClassicUO-Game) · [Русский](RU-CSharp-Using-ClassicUO-Game) · [English](EN-CSharp-Using-ClassicUO-Game) · [Deutsch](DE-CSharp-Using-ClassicUO-Game) · [Français](FR-CSharp-Using-ClassicUO-Game) · [Italiano](IT-CSharp-Using-ClassicUO-Game) · [Español](ES-CSharp-Using-ClassicUO-Game) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game) · [日本語](JA-CSharp-Using-ClassicUO-Game) · [한국어](KO-CSharp-Using-ClassicUO-Game)

# `using ClassicUO.Game;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Clientintegration in die Spielwelt, einschließlich dynamischer Karten.

Beispieltyp `UltimaLive`.

## Wann verwenden

Lies UltimaLiveActive in einem Statusbericht des Clients aus.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Game;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuo.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
