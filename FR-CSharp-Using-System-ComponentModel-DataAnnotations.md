[Українська](CSharp-Using-System-ComponentModel-DataAnnotations) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations)

# `using System.ComponentModel.DataAnnotations;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Règles de validation déclaratives et métadonnées d’affichage.

Type représentatif `RangeAttribute`.

## Quand l’utiliser

Contrôlez les limites d’un intervalle lors de l’application des réglages.

## Disponibilité dans le moteur

- Directive explicite `using System.ComponentModel.DataAnnotations;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.Annotations.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.Annotations.dll`

## Exemple court · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

## Rubriques associées

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`
