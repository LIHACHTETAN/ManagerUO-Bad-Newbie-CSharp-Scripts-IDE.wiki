[Українська](CSharp-Using-System-Drawing-Drawing2D) · [Русский](RU-CSharp-Using-System-Drawing-Drawing2D) · [English](EN-CSharp-Using-System-Drawing-Drawing2D) · [Deutsch](DE-CSharp-Using-System-Drawing-Drawing2D) · [Français](FR-CSharp-Using-System-Drawing-Drawing2D) · [Italiano](IT-CSharp-Using-System-Drawing-Drawing2D) · [Español](ES-CSharp-Using-System-Drawing-Drawing2D) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Drawing2D) · [日本語](JA-CSharp-Using-System-Drawing-Drawing2D) · [한국어](KO-CSharp-Using-System-Drawing-Drawing2D)

# `using System.Drawing.Drawing2D;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Chemins, transformations et options de rendu 2D de Windows GDI+.

Type représentatif `SmoothingMode`.

## Quand l’utiliser

Choisissez l’anticrénelage avant de dessiner des formes vectorielles avec System.Drawing.Common.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Drawing2D;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

## Rubriques associées

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`
