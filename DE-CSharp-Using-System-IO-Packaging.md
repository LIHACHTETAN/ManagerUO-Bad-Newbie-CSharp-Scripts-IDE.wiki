[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Liest oder schreibt Pakete aus Teilen und Beziehungen, etwa Open-XML-Container.

Beispieltyp `Package`.

## Wann verwenden

Verwenden Sie `Package`, wenn Sie Beziehungen zwischen Teilen eines Open-XML-Dokuments finden oder erstellen müssen.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.IO.Packaging;`
- Assemblys `System.IO.Packaging.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.Packaging.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## Verwandte Themen

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
