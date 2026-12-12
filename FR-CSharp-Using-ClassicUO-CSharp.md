[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contexte du script, interface UO et types d’exécution.

Type représentatif `CSharpScriptContext`.

## Quand l’utiliser

Accédez à la sortie depuis un script de jeu en cours via son contexte actif.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.CSharp;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.CSharp.dll`

## Exemple court · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## Exemple pratique · .csx

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- [C# Scripts IDE](FR-CSharp-IDE)
