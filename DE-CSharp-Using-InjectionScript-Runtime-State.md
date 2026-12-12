[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält den Skriptzustand, benannte Listen und gespeicherte Ausrüstungssätze.

Beispieltyp `InjectionRuntimeState`.

## Wann verwenden

Prüfe `InjectionRuntimeState` in Engine-Tests zur Lebensdauer benannter Skriptlisten und gespeicherter Ausrüstungssätze.

## Verfügbarkeit in der Engine

- Explizite Direktive `using InjectionScript.Runtime.State;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `InjectionScript.dll`

## Kurzes Beispiel · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
