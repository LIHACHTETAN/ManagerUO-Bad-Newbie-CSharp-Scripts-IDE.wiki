[Українська](CSharp-Using-System) · [Русский](RU-CSharp-Using-System) · [English](EN-CSharp-Using-System) · [Deutsch](DE-CSharp-Using-System) · [Français](FR-CSharp-Using-System) · [Italiano](IT-CSharp-Using-System) · [Español](ES-CSharp-Using-System) · [繁體中文](ZH-TW-CSharp-Using-System) · [日本語](JA-CSharp-Using-System) · [한국어](KO-CSharp-Using-System)

# `using System;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Types fondamentaux pour les dates, les nombres et les erreurs.

Type représentatif `DateTimeOffset`.

## Quand l’utiliser

Consignez les heures avec DateTimeOffset pour conserver le décalage UTC.

## Disponibilité dans le moteur

- Importé automatiquement dans .csx `using System;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Configuration.ConfigurationManager.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`, `System.Threading.Thread.dll`

## Exemple court · .cs

```csharp
using System;

System.Console.WriteLine(typeof(DateTimeOffset).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;

var ready = new DateTimeOffset(2026, 11, 1, 8, 0, 0, TimeSpan.Zero);
Console.WriteLine(ready.AddMinutes(15).ToString("O"));
```

## Rubriques associées

- [Microsoft Learn · System](https://learn.microsoft.com/dotnet/api/system?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system?view=net-10.0`
