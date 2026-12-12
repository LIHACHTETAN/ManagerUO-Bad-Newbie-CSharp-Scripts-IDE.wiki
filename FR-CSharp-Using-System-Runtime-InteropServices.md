[Українська](CSharp-Using-System-Runtime-InteropServices) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices) · [English](EN-CSharp-Using-System-Runtime-InteropServices) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices) · [Français](FR-CSharp-Using-System-Runtime-InteropServices) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices) · [Español](ES-CSharp-Using-System-Runtime-InteropServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices)

# `using System.Runtime.InteropServices;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Indique les détails de la plateforme et décrit l’interopérabilité entre code managé et code natif.

Type représentatif `RuntimeInformation`.

## Quand l’utiliser

Utilisez `RuntimeInformation.ProcessArchitecture` pour choisir une bibliothèque native adaptée à l’architecture du processus en cours.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- L’assemblage transfère les types à une autre DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
