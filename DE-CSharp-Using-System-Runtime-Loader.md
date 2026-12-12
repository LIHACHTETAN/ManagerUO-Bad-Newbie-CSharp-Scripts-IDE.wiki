[Українська](CSharp-Using-System-Runtime-Loader) · [Русский](RU-CSharp-Using-System-Runtime-Loader) · [English](EN-CSharp-Using-System-Runtime-Loader) · [Deutsch](DE-CSharp-Using-System-Runtime-Loader) · [Français](FR-CSharp-Using-System-Runtime-Loader) · [Italiano](IT-CSharp-Using-System-Runtime-Loader) · [Español](ES-CSharp-Using-System-Runtime-Loader) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Loader) · [日本語](JA-CSharp-Using-System-Runtime-Loader) · [한국어](KO-CSharp-Using-System-Runtime-Loader)

# `using System.Runtime.Loader;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Trennt Assembly-Ladekontexte und deren Auflösungsregeln.

Beispieltyp `AssemblyLoadContext`.

## Wann verwenden

Ermitteln Sie mit `AssemblyLoadContext.GetLoadContext`, welcher Kontext eine bestimmte Assembly in einer Plugin-Anwendung geladen hat.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Loader;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
