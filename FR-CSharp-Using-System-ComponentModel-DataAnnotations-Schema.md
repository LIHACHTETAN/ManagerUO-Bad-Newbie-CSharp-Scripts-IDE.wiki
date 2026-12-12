[Українська](CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations-Schema) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations-Schema)

# `using System.ComponentModel.DataAnnotations.Schema;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Métadonnées de correspondance entre membres d’un modèle et schémas ou colonnes de base de données.

Type représentatif `ColumnAttribute`.

## Quand l’utiliser

Déclarez un nom de colonne existant lorsque l’outil de mappage relationnel reconnaît l’attribut.

## Disponibilité dans le moteur

- Directive explicite `using System.ComponentModel.DataAnnotations.Schema;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.Annotations.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.Annotations.dll`

## Exemple court · .cs

```csharp
using System.ComponentModel.DataAnnotations.Schema;

System.Console.WriteLine(typeof(ColumnAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.ComponentModel.DataAnnotations.Schema;

var mapping = new ColumnAttribute("quantity");
Console.WriteLine(mapping.Name);
```

## Rubriques associées

- [Microsoft Learn · System.ComponentModel.DataAnnotations.Schema](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.schema?view=net-10.0`
