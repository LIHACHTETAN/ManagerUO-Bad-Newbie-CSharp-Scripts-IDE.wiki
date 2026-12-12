[Українська](CSharp-Using-ClassicUO-SessionHost) · [Русский](RU-CSharp-Using-ClassicUO-SessionHost) · [English](EN-CSharp-Using-ClassicUO-SessionHost) · [Deutsch](DE-CSharp-Using-ClassicUO-SessionHost) · [Français](FR-CSharp-Using-ClassicUO-SessionHost) · [Italiano](IT-CSharp-Using-ClassicUO-SessionHost) · [Español](ES-CSharp-Using-ClassicUO-SessionHost) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-SessionHost) · [日本語](JA-CSharp-Using-ClassicUO-SessionHost) · [한국어](KO-CSharp-Using-ClassicUO-SessionHost)

# `using ClassicUO.SessionHost;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Types d’entrée publics des outils de session hébergés.

Type représentatif `SessionTools`.

## Quand l’utiliser

Identifiez l’assembly du processus qui fournit SessionTools.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.SessionHost;`
- Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.SessionHost.dll`

## Exemple court · .cs

```csharp
using ClassicUO.SessionHost;

System.Console.WriteLine(typeof(SessionTools).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.SessionHost;

Console.WriteLine(typeof(SessionTools).Assembly.GetName().Name);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
