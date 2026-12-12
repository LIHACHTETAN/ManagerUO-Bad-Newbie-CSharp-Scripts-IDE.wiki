[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les anciens objets de preuve utilisés par les stratégies d’approbation de .NET Framework.

Type représentatif `Evidence`.

## Quand l’utiliser

Examinez `Evidence` lors d’un audit d’ancienne stratégie d’accès qui utilisait la provenance des assemblys.

## Disponibilité dans le moteur

- Directive explicite `using System.Security.Policy;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Security.AccessControl.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## Rubriques associées

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
