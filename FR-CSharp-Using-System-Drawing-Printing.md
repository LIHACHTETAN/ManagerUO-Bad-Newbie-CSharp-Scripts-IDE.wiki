[Українська](CSharp-Using-System-Drawing-Printing) · [Русский](RU-CSharp-Using-System-Drawing-Printing) · [English](EN-CSharp-Using-System-Drawing-Printing) · [Deutsch](DE-CSharp-Using-System-Drawing-Printing) · [Français](FR-CSharp-Using-System-Drawing-Printing) · [Italiano](IT-CSharp-Using-System-Drawing-Printing) · [Español](ES-CSharp-Using-System-Drawing-Printing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Printing) · [日本語](JA-CSharp-Using-System-Drawing-Printing) · [한국어](KO-CSharp-Using-System-Drawing-Printing)

# `using System.Drawing.Printing;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Mise en page, paramètres et travaux d’impression sous Windows.

Type représentatif `Duplex`.

## Quand l’utiliser

Définissez le côté de reliure ou l’impression recto avant d’ouvrir l’imprimante.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Printing;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

## Rubriques associées

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`
