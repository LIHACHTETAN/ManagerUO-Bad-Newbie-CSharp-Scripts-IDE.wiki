[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Modélise les revendications, les identités et les principaux de sécurité pour prendre des décisions d’autorisation.

Type représentatif `Claim`.

## Quand l’utiliser

Après l’authentification, portez un nom vérifié ou un autre attribut dans `Claim` et `ClaimsIdentity`.

## Disponibilité dans le moteur

- Directive explicite `using System.Security.Claims;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Security.Claims.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Claims.dll`

## Exemple court · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## Rubriques associées

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
