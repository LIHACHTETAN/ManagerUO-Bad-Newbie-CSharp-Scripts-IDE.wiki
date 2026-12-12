[Українська](CSharp-Using-StbTextEditSharp) · [Русский](RU-CSharp-Using-StbTextEditSharp) · [English](EN-CSharp-Using-StbTextEditSharp) · [Deutsch](DE-CSharp-Using-StbTextEditSharp) · [Français](FR-CSharp-Using-StbTextEditSharp) · [Italiano](IT-CSharp-Using-StbTextEditSharp) · [Español](ES-CSharp-Using-StbTextEditSharp) · [繁體中文](ZH-TW-CSharp-Using-StbTextEditSharp) · [日本語](JA-CSharp-Using-StbTextEditSharp) · [한국어](KO-CSharp-Using-StbTextEditSharp)

# `using StbTextEditSharp;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt Bausteine für Bearbeitungszustand, Cursor, Auswahl und Rückgängig-Funktion in Textfeldern bereit.

Beispieltyp `TextEdit`.

## Wann verwenden

Verwende `TextEdit` für ein eigenes Eingabefeld, dessen Cursor, Auswahl und Rückgängig-Verlauf unabhängig vom Rendern verwaltet werden.

## Verfügbarkeit in der Engine

- Explizite Direktive `using StbTextEditSharp;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

## Kurzes Beispiel · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
