[Українська](CSharp-Using-System-Configuration-Assemblies) · [Русский](RU-CSharp-Using-System-Configuration-Assemblies) · [English](EN-CSharp-Using-System-Configuration-Assemblies) · [Deutsch](DE-CSharp-Using-System-Configuration-Assemblies) · [Français](FR-CSharp-Using-System-Configuration-Assemblies) · [Italiano](IT-CSharp-Using-System-Configuration-Assemblies) · [Español](ES-CSharp-Using-System-Configuration-Assemblies) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Assemblies) · [日本語](JA-CSharp-Using-System-Configuration-Assemblies) · [한국어](KO-CSharp-Using-System-Configuration-Assemblies)

# `using System.Configuration.Assemblies;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Historische Hash- und Kompatibilitätskennungen für Assemblys.

Beispieltyp `AssemblyHashAlgorithm`.

## Wann verwenden

Prüfe die Einträge in den Metadaten eines älteren Pakets oder einer alten Assembly.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Configuration.Assemblies;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Configuration.Assemblies;

System.Console.WriteLine(typeof(AssemblyHashAlgorithm).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Configuration.Assemblies;

Console.WriteLine(string.Join(", ", Enum.GetNames<AssemblyHashAlgorithm>()));
```

## Verwandte Themen

- [Microsoft Learn · System.Configuration.Assemblies](https://learn.microsoft.com/dotnet/api/system.configuration.assemblies?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.assemblies?view=net-10.0`
