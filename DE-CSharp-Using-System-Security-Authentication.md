[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definiert Authentifizierungsfehler und Protokollkennungen.

Beispieltyp `SslProtocols`.

## Wann verwenden

Nutzen Sie `SslProtocols.None`, wenn der TLS-Client die Version gemäß Plattformrichtlinie aushandeln lassen soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Authentication;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## Verwandte Themen

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
