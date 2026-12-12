[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält Konsolenfunktionen für die interne CLR-Implementierung.

Beispieltyp `Internal.Console`.

## Wann verwenden

Prüfe bei der CLR-Abhängigkeitsdiagnose die Assembly von `Internal.Console`. Für Konsolenausgaben der Anwendung dient `System.Console`.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Internal;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## Verwandte Themen

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
