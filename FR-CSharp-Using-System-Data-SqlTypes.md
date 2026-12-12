[Українська](CSharp-Using-System-Data-SqlTypes) · [Русский](RU-CSharp-Using-System-Data-SqlTypes) · [English](EN-CSharp-Using-System-Data-SqlTypes) · [Deutsch](DE-CSharp-Using-System-Data-SqlTypes) · [Français](FR-CSharp-Using-System-Data-SqlTypes) · [Italiano](IT-CSharp-Using-System-Data-SqlTypes) · [Español](ES-CSharp-Using-System-Data-SqlTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlTypes) · [日本語](JA-CSharp-Using-System-Data-SqlTypes) · [한국어](KO-CSharp-Using-System-Data-SqlTypes)

# `using System.Data.SqlTypes;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Types scalaires compatibles SQL, dont les entiers et décimaux nullables.

Type représentatif `SqlInt32`.

## Quand l’utiliser

Distinguez SQL NULL d’un zéro numérique en traitant les résultats d’une base.

## Disponibilité dans le moteur

- Directive explicite `using System.Data.SqlTypes;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Data.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Exemple court · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

## Rubriques associées

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`
