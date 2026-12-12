[Українська](CSharp-Using-ClassicUO-Utility-Collections) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Collections) · [English](EN-CSharp-Using-ClassicUO-Utility-Collections) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Collections) · [Français](FR-CSharp-Using-ClassicUO-Utility-Collections) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Collections) · [Español](ES-CSharp-Using-ClassicUO-Utility-Collections) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Collections) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Collections) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Collections)

# `using ClassicUO.Utility.Collections;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Conteneurs du client, dont des files à deux extrémités et des listes mutualisées.

Type représentatif `Deque<T>`.

## Quand l’utiliser

Utilisez une Deque pour insérer ou retirer du travail aux deux extrémités.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Utility.Collections;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Utility.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
