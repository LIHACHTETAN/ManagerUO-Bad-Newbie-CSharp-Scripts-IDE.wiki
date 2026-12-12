[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Tables relationnelles et jeux de données en mémoire, ainsi que leurs énumérations.

Type représentatif `DataTable`.

## Quand l’utiliser

Rassemblez les résultats tabulaires pendant la préparation d’un rapport ou d’un export.

## Disponibilité dans le moteur

- Directive explicite `using System.Data;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Data.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## Exemple court · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## Rubriques associées

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
