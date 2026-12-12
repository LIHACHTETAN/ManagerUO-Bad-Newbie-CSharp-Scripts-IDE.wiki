[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Modelliert Ansprüche, Identitäten und Sicherheitsprinzipale für Autorisierungsentscheidungen.

Beispieltyp `Claim`.

## Wann verwenden

Transportieren Sie nach erfolgreicher Authentifizierung einen bestätigten Namen oder andere Benutzermerkmale mit `Claim` und `ClaimsIdentity`.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Claims;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Security.Claims.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Claims.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
