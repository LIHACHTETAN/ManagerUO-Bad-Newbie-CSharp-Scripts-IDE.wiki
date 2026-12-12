[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält Web-Hilfsfunktionen zum Codieren von URLs, HTML und Abfragetext.

Beispieltyp `HttpUtility`.

## Wann verwenden

Lesen Sie mit `HttpUtility.ParseQueryString` in Kompatibilitätscode einen benannten Parameter aus der URL-Abfrage.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Web;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Web.HttpUtility.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## Verwandte Themen

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
