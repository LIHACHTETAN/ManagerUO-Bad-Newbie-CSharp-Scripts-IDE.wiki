[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient des utilitaires Web pour encoder les URL, le HTML et les chaînes de requête.

Type représentatif `HttpUtility`.

## Quand l’utiliser

Utilisez `HttpUtility.ParseQueryString` dans le code de compatibilité pour lire un paramètre nommé de la requête d’une URL.

## Disponibilité dans le moteur

- Directive explicite `using System.Web;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Web.HttpUtility.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## Exemple court · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## Rubriques associées

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
