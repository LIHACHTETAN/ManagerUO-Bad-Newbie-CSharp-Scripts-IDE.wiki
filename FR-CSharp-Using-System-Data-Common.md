[Українська](CSharp-Using-System-Data-Common) · [Русский](RU-CSharp-Using-System-Data-Common) · [English](EN-CSharp-Using-System-Data-Common) · [Deutsch](DE-CSharp-Using-System-Data-Common) · [Français](FR-CSharp-Using-System-Data-Common) · [Italiano](IT-CSharp-Using-System-Data-Common) · [Español](ES-CSharp-Using-System-Data-Common) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Common) · [日本語](JA-CSharp-Using-System-Data-Common) · [한국어](KO-CSharp-Using-System-Data-Common)

# `using System.Data.Common;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Classes de base et utilitaires ADO.NET indépendants du fournisseur.

Type représentatif `DbConnectionStringBuilder`.

## Quand l’utiliser

Construisez des options de connexion nommées avec un générateur. L’exemple manipule uniquement les paramètres.

## Disponibilité dans le moteur

- Directive explicite `using System.Data.Common;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Data.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.Common.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

## Rubriques associées

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`
