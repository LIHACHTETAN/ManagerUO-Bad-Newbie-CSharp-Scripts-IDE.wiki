[Українська](CSharp-Using-System-Data-Sql) · [Русский](RU-CSharp-Using-System-Data-Sql) · [English](EN-CSharp-Using-System-Data-Sql) · [Deutsch](DE-CSharp-Using-System-Data-Sql) · [Français](FR-CSharp-Using-System-Data-Sql) · [Italiano](IT-CSharp-Using-System-Data-Sql) · [Español](ES-CSharp-Using-System-Data-Sql) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Sql) · [日本語](JA-CSharp-Using-System-Data-Sql) · [한국어](KO-CSharp-Using-System-Data-Sql)

# `using System.Data.Sql;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Métadonnées historiques des demandes de notification SQL.

Type représentatif `SqlNotificationRequest`.

## Quand l’utiliser

Inspectez une demande d’une intégration SQL Server existante avant de l’associer à une commande.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Data.Sql;`
- Assemblages `System.Data.SqlClient.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.SqlClient.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Data.Sql;

System.Console.WriteLine(typeof(SqlNotificationRequest).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Data.Sql;

var request = new SqlNotificationRequest { Timeout = 30 };
Console.WriteLine(request.Timeout);
```

## Rubriques associées

- [Microsoft Learn · System.Data.Sql](https://learn.microsoft.com/dotnet/api/system.data.sql?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sql?view=dotnet-plat-ext-10.0`
