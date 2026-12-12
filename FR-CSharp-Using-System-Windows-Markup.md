[Українська](CSharp-Using-System-Windows-Markup) · [Русский](RU-CSharp-Using-System-Windows-Markup) · [English](EN-CSharp-Using-System-Windows-Markup) · [Deutsch](DE-CSharp-Using-System-Windows-Markup) · [Français](FR-CSharp-Using-System-Windows-Markup) · [Italiano](IT-CSharp-Using-System-Windows-Markup) · [Español](ES-CSharp-Using-System-Windows-Markup) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Markup) · [日本語](JA-CSharp-Using-System-Windows-Markup) · [한국어](KO-CSharp-Using-System-Windows-Markup)

# `using System.Windows.Markup;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les métadonnées utilisées par les outils XAML pour sérialiser les valeurs.

Type représentatif `ValueSerializerAttribute`.

## Quand l’utiliser

Consultez `ValueSerializerAttribute` quand un outil XAML recherche le mécanisme propre au type pour convertir une valeur en texte.

## Disponibilité dans le moteur

- Directive explicite `using System.Windows.Markup;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ObjectModel.dll`
- L’assemblage transfère les types à une autre DLL `System.ObjectModel.dll`

## Exemple court · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Rubriques associées

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
