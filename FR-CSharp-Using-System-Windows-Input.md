[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Définit un contrat de commande couramment utilisé dans les liaisons d’interface utilisateur.

Type représentatif `ICommand`.

## Quand l’utiliser

Liez `ICommand` à un bouton dans une interface compatible quand `CanExecute` doit en déterminer la disponibilité.

## Disponibilité dans le moteur

- Directive explicite `using System.Windows.Input;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ObjectModel.dll`
- L’assemblage transfère les types à une autre DLL `System.ObjectModel.dll`

## Exemple court · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## Rubriques associées

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
