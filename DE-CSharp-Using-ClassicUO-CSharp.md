[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Skriptkontext, UO-Schnittstelle und Typen der Ausführung.

Beispieltyp `CSharpScriptContext`.

## Wann verwenden

Greife in einem laufenden Spielskript über den aktiven Kontext auf die Skriptausgabe zu.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.CSharp;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.CSharp.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## Praxisbeispiel · .csx

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- [C# Scripts IDE](DE-CSharp-IDE)
