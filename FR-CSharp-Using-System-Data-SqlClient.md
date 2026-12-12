[Українська](CSharp-Using-System-Data-SqlClient) · [Русский](RU-CSharp-Using-System-Data-SqlClient) · [English](EN-CSharp-Using-System-Data-SqlClient) · [Deutsch](DE-CSharp-Using-System-Data-SqlClient) · [Français](FR-CSharp-Using-System-Data-SqlClient) · [Italiano](IT-CSharp-Using-System-Data-SqlClient) · [Español](ES-CSharp-Using-System-Data-SqlClient) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlClient) · [日本語](JA-CSharp-Using-System-Data-SqlClient) · [한국어](KO-CSharp-Using-System-Data-SqlClient)

# `using System.Data.SqlClient;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Ancien fournisseur ADO.NET pour SQL Server.

Type représentatif `SqlConnectionStringBuilder`.

## Quand l’utiliser

Dans un projet System.Data.SqlClient existant, utilisez le générateur pour valider les noms d’options du fournisseur.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Data.SqlClient;`
- Assemblages `System.Data.SqlClient.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.SqlClient.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Data.SqlClient;

System.Console.WriteLine(typeof(SqlConnectionStringBuilder).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Data.SqlClient;

var profile = new SqlConnectionStringBuilder { InitialCatalog = "Inventory", ConnectTimeout = 5 };
Console.WriteLine(profile.ConnectTimeout);
```

## Rubriques associées

- [Microsoft Learn · System.Data.SqlClient](https://learn.microsoft.com/dotnet/api/system.data.sqlclient?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient?view=dotnet-plat-ext-10.0`
