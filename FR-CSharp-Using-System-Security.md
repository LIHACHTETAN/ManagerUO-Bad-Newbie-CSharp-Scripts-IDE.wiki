[Українська](CSharp-Using-System-Security) · [Русский](RU-CSharp-Using-System-Security) · [English](EN-CSharp-Using-System-Security) · [Deutsch](DE-CSharp-Using-System-Security) · [Français](FR-CSharp-Using-System-Security) · [Italiano](IT-CSharp-Using-System-Security) · [Español](ES-CSharp-Using-System-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Security) · [日本語](JA-CSharp-Using-System-Security) · [한국어](KO-CSharp-Using-System-Security)

# `using System.Security;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les exceptions communes de sécurité et les anciens contrats d’approbation.

Type représentatif `SecurityException`.

## Quand l’utiliser

Interceptez `SecurityException` si l’application doit afficher ou journaliser un refus d’accès signalé par une bibliothèque.

## Disponibilité dans le moteur

- Directive explicite `using System.Security;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

## Rubriques associées

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
