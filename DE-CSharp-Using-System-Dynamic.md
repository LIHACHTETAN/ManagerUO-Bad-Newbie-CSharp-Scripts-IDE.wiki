[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Bindungsabstraktionen für dynamische Sprachen und erweiterbare Objektstrukturen.

Beispieltyp `ExpandoObject`.

## Wann verwenden

Erstelle ein temporäres Objekt, dessen Member ein Kompatibilitätsadapter zur Laufzeit ergänzt.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Dynamic;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Linq.Expressions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## Verwandte Themen

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
