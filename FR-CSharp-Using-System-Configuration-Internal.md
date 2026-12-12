[Українська](CSharp-Using-System-Configuration-Internal) · [Русский](RU-CSharp-Using-System-Configuration-Internal) · [English](EN-CSharp-Using-System-Configuration-Internal) · [Deutsch](DE-CSharp-Using-System-Configuration-Internal) · [Français](FR-CSharp-Using-System-Configuration-Internal) · [Italiano](IT-CSharp-Using-System-Configuration-Internal) · [Español](ES-CSharp-Using-System-Configuration-Internal) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Internal) · [日本語](JA-CSharp-Using-System-Configuration-Internal) · [한국어](KO-CSharp-Using-System-Configuration-Internal)

# `using System.Configuration.Internal;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contrats d’intégration d’hôtes pour System.Configuration.

Type représentatif `IConfigErrorInfo`.

## Quand l’utiliser

Identifiez par son type l’interface qui fournit les détails d’erreur d’un ancien hôte de configuration.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Configuration.Internal;`
- Assemblages `System.Configuration.ConfigurationManager.dll`
- L’assemblage transfère les types à une autre DLL `System.Configuration.ConfigurationManager.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Configuration.Internal;

System.Console.WriteLine(typeof(IConfigErrorInfo).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Configuration.Internal;

Console.WriteLine(typeof(IConfigErrorInfo).IsInterface);
```

## Rubriques associées

- [Microsoft Learn · System.Configuration.Internal](https://learn.microsoft.com/dotnet/api/system.configuration.internal?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.internal?view=dotnet-plat-ext-10.0`
