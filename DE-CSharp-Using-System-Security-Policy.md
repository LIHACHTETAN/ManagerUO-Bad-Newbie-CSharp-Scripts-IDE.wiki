[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält historische Nachweisobjekte für Vertrauensrichtlinien in .NET Framework.

Beispieltyp `Evidence`.

## Wann verwenden

Prüfen Sie `Evidence`, wenn eine frühere Codezugriffsrichtlinie die Herkunft einer Assembly bewertete.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Policy;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Security.AccessControl.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
