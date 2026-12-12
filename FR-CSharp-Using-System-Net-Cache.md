[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les stratégies de cache de l’ancienne API WebRequest.

Type représentatif `HttpRequestCachePolicy`.

## Quand l’utiliser

Utilisez `HttpRequestCachePolicy` pour diagnostiquer le rechargement des ressources dans une ancienne intégration `WebRequest`.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Cache;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## Exemple court · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
