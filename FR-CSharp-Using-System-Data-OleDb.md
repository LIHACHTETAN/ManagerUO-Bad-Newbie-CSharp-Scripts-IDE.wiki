[Українська](CSharp-Using-System-Data-OleDb) · [Русский](RU-CSharp-Using-System-Data-OleDb) · [English](EN-CSharp-Using-System-Data-OleDb) · [Deutsch](DE-CSharp-Using-System-Data-OleDb) · [Français](FR-CSharp-Using-System-Data-OleDb) · [Italiano](IT-CSharp-Using-System-Data-OleDb) · [Español](ES-CSharp-Using-System-Data-OleDb) · [繁體中文](ZH-TW-CSharp-Using-System-Data-OleDb) · [日本語](JA-CSharp-Using-System-Data-OleDb) · [한국어](KO-CSharp-Using-System-Data-OleDb)

# `using System.Data.OleDb;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Types ADO.NET pour les fournisseurs Windows OLE DB existants.

Type représentatif `OleDbType`.

## Quand l’utiliser

Choisissez un type de colonne OLE DB dans un outil qui lit une base Access locale. Référencez le fournisseur.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Data.OleDb;`
- Assemblages `System.Data.OleDb.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

## Rubriques associées

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`
