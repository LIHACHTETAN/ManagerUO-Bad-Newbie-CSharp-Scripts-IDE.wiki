[Українська](CSharp-Using-Microsoft-Xna-Framework-Design) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Design) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Design) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Design) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Design) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Design) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Design) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Design) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Design) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Design)

# `using Microsoft.Xna.Framework.Design;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Convertisseurs pour les types mathématiques FNA et les valeurs de conception.

Type représentatif `Vector2Converter`.

## Quand l’utiliser

Lisez ou convertissez un vecteur dans une grille de propriétés utilisant TypeConverter.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.Xna.Framework.Design;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `FNA.dll`

## Exemple court · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

## Rubriques associées

- [FNA](https://fna-xna.github.io/)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
