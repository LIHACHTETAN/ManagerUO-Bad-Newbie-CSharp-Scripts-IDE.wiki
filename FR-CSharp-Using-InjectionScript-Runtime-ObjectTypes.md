[Українська](CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [English](EN-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Français](FR-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Español](ES-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-ObjectTypes)

# `using InjectionScript.Runtime.ObjectTypes;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Décrit les types et les membres du catalogue d’objets natifs du moteur.

Type représentatif `NativeObjectTypeInfo`.

## Quand l’utiliser

Consultez `NativeObjectTypeInfo` pour afficher dans l’aide à la saisie ou la documentation la fabrique enregistrée et les membres d’un objet du moteur.

## Disponibilité dans le moteur

- Directive explicite `using InjectionScript.Runtime.ObjectTypes;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `InjectionScript.dll`

## Exemple court · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
