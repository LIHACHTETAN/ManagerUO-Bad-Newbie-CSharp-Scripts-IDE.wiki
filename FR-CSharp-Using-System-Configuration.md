[Українська](CSharp-Using-System-Configuration) · [Русский](RU-CSharp-Using-System-Configuration) · [English](EN-CSharp-Using-System-Configuration) · [Deutsch](DE-CSharp-Using-System-Configuration) · [Français](FR-CSharp-Using-System-Configuration) · [Italiano](IT-CSharp-Using-System-Configuration) · [Español](ES-CSharp-Using-System-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration) · [日本語](JA-CSharp-Using-System-Configuration) · [한국어](KO-CSharp-Using-System-Configuration)

# `using System.Configuration;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Types de compatibilité pour la configuration XML d’applications.

Type représentatif `AppSettingsSection`.

## Quand l’utiliser

Maintenez le code qui lit les sections app.config. Ajoutez System.Configuration.ConfigurationManager selon la cible.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Configuration;`
- Assemblages `System.Configuration.ConfigurationManager.dll`
- L’assemblage transfère les types à une autre DLL `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

## Rubriques associées

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`
