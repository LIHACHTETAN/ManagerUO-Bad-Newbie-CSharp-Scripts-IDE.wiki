[Українська](CSharp-Using-System-Text-RegularExpressions) · [Русский](RU-CSharp-Using-System-Text-RegularExpressions) · [English](EN-CSharp-Using-System-Text-RegularExpressions) · [Deutsch](DE-CSharp-Using-System-Text-RegularExpressions) · [Français](FR-CSharp-Using-System-Text-RegularExpressions) · [Italiano](IT-CSharp-Using-System-Text-RegularExpressions) · [Español](ES-CSharp-Using-System-Text-RegularExpressions) · [繁體中文](ZH-TW-CSharp-Using-System-Text-RegularExpressions) · [日本語](JA-CSharp-Using-System-Text-RegularExpressions) · [한국어](KO-CSharp-Using-System-Text-RegularExpressions)

# `using System.Text.RegularExpressions;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Recherche, valide et remplace du texte à l’aide de motifs.

Type représentatif `Regex`.

## Quand l’utiliser

Utilisez `Regex.Match` pour extraire une portion de texte au format connu, comme le nombre d’une ligne de compteur.

## Disponibilité dans le moteur

- Directive explicite `using System.Text.RegularExpressions;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.RegularExpressions.dll`
- L’assemblage transfère les types à une autre DLL `System.Text.RegularExpressions.dll`

## Exemple court · .cs

```csharp
using System.Text.RegularExpressions;

System.Console.WriteLine(typeof(Regex).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.RegularExpressions;
using System;

var match = Regex.Match("ore: 42", @"\d+");
Console.WriteLine(match.Value);
```

## Rubriques associées

- [Microsoft Learn · System.Text.RegularExpressions](https://learn.microsoft.com/dotnet/api/system.text.regularexpressions?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
