[Українська](CSharp-Using-System-Runtime) · [Русский](RU-CSharp-Using-System-Runtime) · [English](EN-CSharp-Using-System-Runtime) · [Deutsch](DE-CSharp-Using-System-Runtime) · [Français](FR-CSharp-Using-System-Runtime) · [Italiano](IT-CSharp-Using-System-Runtime) · [Español](ES-CSharp-Using-System-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime) · [日本語](JA-CSharp-Using-System-Runtime) · [한국어](KO-CSharp-Using-System-Runtime)

# `using System.Runtime;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Macht Eigenschaften der CLR-Laufzeit und Einstellungen der Garbage Collection verfügbar.

Beispieltyp `GCSettings`.

## Wann verwenden

Erfassen Sie mit `GCSettings.IsServerGC` den tatsächlichen GC-Modus des Prozesses im Leistungsbericht.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
