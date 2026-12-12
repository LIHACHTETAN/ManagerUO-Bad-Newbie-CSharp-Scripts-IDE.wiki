[Українська](CSharp-Using-System-ComponentModel) · [Русский](RU-CSharp-Using-System-ComponentModel) · [English](EN-CSharp-Using-System-ComponentModel) · [Deutsch](DE-CSharp-Using-System-ComponentModel) · [Français](FR-CSharp-Using-System-ComponentModel) · [Italiano](IT-CSharp-Using-System-ComponentModel) · [Español](ES-CSharp-Using-System-ComponentModel) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel) · [日本語](JA-CSharp-Using-System-ComponentModel) · [한국어](KO-CSharp-Using-System-ComponentModel)

# `using System.ComponentModel;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Composants, descripteurs de propriétés et convertisseurs.

Type représentatif `TypeDescriptor`.

## Quand l’utiliser

Convertissez une valeur de réglage avec le convertisseur enregistré et une culture explicite.

## Disponibilité dans le moteur

- Directive explicite `using System.ComponentModel;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

## Rubriques associées

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`
