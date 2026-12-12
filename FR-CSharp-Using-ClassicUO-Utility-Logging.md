[Українська](CSharp-Using-ClassicUO-Utility-Logging) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Logging) · [English](EN-CSharp-Using-ClassicUO-Utility-Logging) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Logging) · [Français](FR-CSharp-Using-ClassicUO-Utility-Logging) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Logging) · [Español](ES-CSharp-Using-ClassicUO-Utility-Logging) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Logging) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Logging) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Logging)

# `using ClassicUO.Utility.Logging;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Journal du client et indicateurs de niveaux.

Type représentatif `LogTypes`.

## Quand l’utiliser

Installez le masque LogTypes souhaité dans un journaliseur existant.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Utility.Logging;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Utility.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
