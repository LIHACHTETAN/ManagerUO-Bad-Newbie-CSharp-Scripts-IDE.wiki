[Українська](CSharp-Using-MP3Sharp-Support) · [Русский](RU-CSharp-Using-MP3Sharp-Support) · [English](EN-CSharp-Using-MP3Sharp-Support) · [Deutsch](DE-CSharp-Using-MP3Sharp-Support) · [Français](FR-CSharp-Using-MP3Sharp-Support) · [Italiano](IT-CSharp-Using-MP3Sharp-Support) · [Español](ES-CSharp-Using-MP3Sharp-Support) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Support) · [日本語](JA-CSharp-Using-MP3Sharp-Support) · [한국어](KO-CSharp-Using-MP3Sharp-Support)

# `using MP3Sharp.Support;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les utilitaires de compatibilité utilisés par l’implémentation du décodeur MP3.

Type représentatif `SupportClass`.

## Quand l’utiliser

Consultez `SupportClass` lorsque vous maintenez du code de décodage MP3 porté qui utilise encore ses méthodes de compatibilité.

## Disponibilité dans le moteur

- Directive explicite `using MP3Sharp.Support;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `MP3Sharp.dll`

## Exemple court · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

## Rubriques associées

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
