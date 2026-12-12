[Українська](CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Русский](RU-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [English](EN-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Deutsch](DE-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Français](FR-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Italiano](IT-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Español](ES-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [日本語](JA-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [한국어](KO-CSharp-Using-System-Security-Authentication-ExtendedProtection)

# `using System.Security.Authentication.ExtendedProtection;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Beschreibt Kanalbindung und Richtlinien für die erweiterte Authentifizierung.

Beispieltyp `ExtendedProtectionPolicy`.

## Wann verwenden

Prüfen Sie `ExtendedProtectionPolicy`, wenn Sie eine integrierte Windows-Authentifizierung auf erforderliche Kanalbindung untersuchen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Security.Authentication.ExtendedProtection;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

## Verwandte Themen

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
