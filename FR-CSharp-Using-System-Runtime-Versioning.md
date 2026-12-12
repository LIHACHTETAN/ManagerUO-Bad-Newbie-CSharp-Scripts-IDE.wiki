[Українська](CSharp-Using-System-Runtime-Versioning) · [Русский](RU-CSharp-Using-System-Runtime-Versioning) · [English](EN-CSharp-Using-System-Runtime-Versioning) · [Deutsch](DE-CSharp-Using-System-Runtime-Versioning) · [Français](FR-CSharp-Using-System-Runtime-Versioning) · [Italiano](IT-CSharp-Using-System-Runtime-Versioning) · [Español](ES-CSharp-Using-System-Runtime-Versioning) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Versioning) · [日本語](JA-CSharp-Using-System-Runtime-Versioning) · [한국어](KO-CSharp-Using-System-Runtime-Versioning)

# `using System.Runtime.Versioning;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Indique les frameworks cibles, les plateformes et les exigences de compatibilité.

Type représentatif `TargetFrameworkAttribute`.

## Quand l’utiliser

Utilisez `FrameworkName` pour lire la famille et la version du framework cible dans les métadonnées d’un assembly.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Versioning;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
