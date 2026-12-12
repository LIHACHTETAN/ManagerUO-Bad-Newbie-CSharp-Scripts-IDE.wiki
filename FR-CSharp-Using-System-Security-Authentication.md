[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Définit les erreurs d’authentification et les identifiants de protocoles.

Type représentatif `SslProtocols`.

## Quand l’utiliser

Utilisez `SslProtocols.None` pour laisser la plateforme négocier la version TLS selon sa stratégie.

## Disponibilité dans le moteur

- Directive explicite `using System.Security.Authentication;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Exemple court · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## Rubriques associées

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
