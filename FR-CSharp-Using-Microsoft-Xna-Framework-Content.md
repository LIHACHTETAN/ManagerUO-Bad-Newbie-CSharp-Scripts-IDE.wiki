[Українська](CSharp-Using-Microsoft-Xna-Framework-Content) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Content) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Content) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Content) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Content) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Content) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Content) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Content) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Content) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Content)

# `using Microsoft.Xna.Framework.Content;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Chargement de ressources compilées et métadonnées de sérialisation XNA/FNA.

Type représentatif `ContentSerializerAttribute`.

## Quand l’utiliser

Consultez les options d’un modèle de contenu avant de démarrer le moteur graphique ou audio.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.Xna.Framework.Content;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `FNA.dll`

## Exemple court · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

## Rubriques associées

- [FNA](https://fna-xna.github.io/)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
