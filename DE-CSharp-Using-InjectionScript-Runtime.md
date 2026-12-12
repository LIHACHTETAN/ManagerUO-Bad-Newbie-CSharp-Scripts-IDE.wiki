[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält die Injection-Kompatibilitätsverträge für Spielaufrufe, Zustand und Bewegung.

Beispieltyp `FollowComparison`.

## Wann verwenden

Verwende `FollowComparison`, wenn eine `Follow`-Stoppbedingung Höhe oder Abstand mit einem Grenzwert vergleicht.

## Verfügbarkeit in der Engine

- Explizite Direktive `using InjectionScript.Runtime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `InjectionScript.dll`

## Kurzes Beispiel · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
