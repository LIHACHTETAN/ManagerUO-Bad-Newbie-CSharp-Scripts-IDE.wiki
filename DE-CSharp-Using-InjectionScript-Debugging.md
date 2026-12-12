[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt Debugger-Momentaufnahmen, beobachtete Aufrufe und Haltepunkte dar.

Beispieltyp `DebugVariableSnapshot`.

## Wann verwenden

Zeige im Debugger mit `DebugVariableSnapshot` den an einem Haltepunkt erfassten Variablenwert an.

## Verfügbarkeit in der Engine

- Explizite Direktive `using InjectionScript.Debugging;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `InjectionScript.dll`

## Kurzes Beispiel · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
