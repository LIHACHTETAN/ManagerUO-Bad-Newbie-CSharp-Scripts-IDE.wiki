[Українська](CSharp-Using-System-Text-Unicode) · [Русский](RU-CSharp-Using-System-Text-Unicode) · [English](EN-CSharp-Using-System-Text-Unicode) · [Deutsch](DE-CSharp-Using-System-Text-Unicode) · [Français](FR-CSharp-Using-System-Text-Unicode) · [Italiano](IT-CSharp-Using-System-Text-Unicode) · [Español](ES-CSharp-Using-System-Text-Unicode) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Unicode) · [日本語](JA-CSharp-Using-System-Text-Unicode) · [한국어](KO-CSharp-Using-System-Text-Unicode)

# `using System.Text.Unicode;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Définit des blocs Unicode et des utilitaires pour traiter directement le texte UTF-8.

Type représentatif `UnicodeRanges`.

## Quand l’utiliser

Utilisez `UnicodeRanges` pour autoriser une plage particulière dans un encodeur, comme le latin de base.

## Disponibilité dans le moteur

- Directive explicite `using System.Text.Unicode;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

## Rubriques associées

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
