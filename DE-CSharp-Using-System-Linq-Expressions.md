[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Erstellt analysierbare Ausdrucksbäume für Abfragen oder dynamische Regeln.

Beispieltyp `Expression`.

## Wann verwenden

Verwenden Sie `Expression<Func<…>>` für eine Bedingung, deren Struktur der Abfragegenerator lesen muss oder die Sie erst konstruieren und dann zu einem Delegaten kompilieren.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Linq.Expressions;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Linq.Expressions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Linq.Expressions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## Verwandte Themen

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
