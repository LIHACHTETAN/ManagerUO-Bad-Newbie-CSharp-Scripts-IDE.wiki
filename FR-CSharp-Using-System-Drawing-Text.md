[Українська](CSharp-Using-System-Drawing-Text) · [Русский](RU-CSharp-Using-System-Drawing-Text) · [English](EN-CSharp-Using-System-Drawing-Text) · [Deutsch](DE-CSharp-Using-System-Drawing-Text) · [Français](FR-CSharp-Using-System-Drawing-Text) · [Italiano](IT-CSharp-Using-System-Drawing-Text) · [Español](ES-CSharp-Using-System-Drawing-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Text) · [日本語](JA-CSharp-Using-System-Drawing-Text) · [한국어](KO-CSharp-Using-System-Drawing-Text)

# `using System.Drawing.Text;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Indications de rendu du texte GDI+ et collections de polices.

Type représentatif `TextRenderingHint`.

## Quand l’utiliser

Choisissez le lissage d’un libellé dans une application de dessin Windows.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Drawing.Text;`
- Assemblages `System.Drawing.Common.dll`
- L’assemblage transfère les types à une autre DLL `System.Drawing.Common.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

## Rubriques associées

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`
