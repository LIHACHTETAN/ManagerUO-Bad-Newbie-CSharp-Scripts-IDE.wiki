[Українська](CSharp-Using-System-ComponentModel-Design) · [Русский](RU-CSharp-Using-System-ComponentModel-Design) · [English](EN-CSharp-Using-System-ComponentModel-Design) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design) · [Français](FR-CSharp-Using-System-ComponentModel-Design) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design) · [Español](ES-CSharp-Using-System-ComponentModel-Design) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design) · [日本語](JA-CSharp-Using-System-ComponentModel-Design) · [한국어](KO-CSharp-Using-System-ComponentModel-Design)

# `using System.ComponentModel.Design;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Services et points d’extension des concepteurs de composants.

Type représentatif `ServiceContainer`.

## Quand l’utiliser

Fournissez un auxiliaire de conception dans un conteneur de services libéré avec l’éditeur.

## Disponibilité dans le moteur

- Directive explicite `using System.ComponentModel.Design;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.ComponentModel.TypeConverter.dll`
- L’assemblage transfère les types à une autre DLL `System.ComponentModel.TypeConverter.dll`

## Exemple court · .cs

```csharp
using System.ComponentModel.Design;

System.Console.WriteLine(typeof(ServiceContainer).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.ComponentModel.Design;

using var services = new ServiceContainer();
services.AddService(typeof(System.Globalization.CultureInfo),
    System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine(services.GetService(typeof(System.Globalization.CultureInfo)) is not null);
```

## Rubriques associées

- [Microsoft Learn · System.ComponentModel.Design](https://learn.microsoft.com/dotnet/api/system.componentmodel.design?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design?view=net-10.0`
