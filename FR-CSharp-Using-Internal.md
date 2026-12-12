[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les mécanismes de console internes à l’implémentation du CLR.

Type représentatif `Internal.Console`.

## Quand l’utiliser

Vérifiez l’assembly qui déclare `Internal.Console` lors du diagnostic des dépendances du CLR. Pour écrire dans la console de l’application, utilisez `System.Console`.

## Disponibilité dans le moteur

- Directive explicite `using Internal;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## Rubriques associées

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
