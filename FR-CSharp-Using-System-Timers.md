[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Planifie, au moyen d’un minuteur, des événements uniques ou répétés à l’expiration d’un intervalle.

Type représentatif `Timer`.

## Quand l’utiliser

Configurez `AutoReset = false` sur `System.Timers.Timer` pour déclencher un seul rappel de diagnostic après un intervalle.

## Disponibilité dans le moteur

- Directive explicite `using System.Timers;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.TypeConverter.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.TypeConverter.dll`

## Exemple court · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## Rubriques associées

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
