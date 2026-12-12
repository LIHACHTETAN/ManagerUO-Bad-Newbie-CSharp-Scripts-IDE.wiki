[Українська](CSharp-Using-System-Security) · [Русский](RU-CSharp-Using-System-Security) · [English](EN-CSharp-Using-System-Security) · [Deutsch](DE-CSharp-Using-System-Security) · [Français](FR-CSharp-Using-System-Security) · [Italiano](IT-CSharp-Using-System-Security) · [Español](ES-CSharp-Using-System-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Security) · [日本語](JA-CSharp-Using-System-Security) · [한국어](KO-CSharp-Using-System-Security)

# `using System.Security;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält allgemeine sicherheitsbezogene Ausnahmen und ältere Vertrauensverträge.

Beispieltyp `SecurityException`.

## Wann verwenden

Fangen Sie `SecurityException` ab, wenn Ihre Anwendung eine von der Bibliothek gemeldete Zugriffsverweigerung anzeigen oder protokollieren soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

## Verwandte Themen

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
