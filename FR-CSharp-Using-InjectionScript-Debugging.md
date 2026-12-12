[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Représente les instantanés du débogueur, les appels observés et les points d’arrêt.

Type représentatif `DebugVariableSnapshot`.

## Quand l’utiliser

Utilisez `DebugVariableSnapshot` pour afficher dans le débogueur la valeur d’une variable capturée à un point d’arrêt.

## Disponibilité dans le moteur

- Directive explicite `using InjectionScript.Debugging;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `InjectionScript.dll`

## Exemple court · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
