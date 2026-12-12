[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Définit les rappels de bas niveau des extensions et les types d’interopérabilité de l’adaptateur client.

Type représentatif `OnCastSpell`.

## Quand l’utiliser

Vérifiez la signature de `OnCastSpell` lorsque le rappel de lancement de sort d’un plugin doit correspondre à la version du client.

## Disponibilité dans le moteur

- Directive explicite `using CUO_API;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `cuoapi.dll`

## Exemple court · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
