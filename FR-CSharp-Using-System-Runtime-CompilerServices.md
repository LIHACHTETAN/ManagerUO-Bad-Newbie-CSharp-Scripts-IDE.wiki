[Українська](CSharp-Using-System-Runtime-CompilerServices) · [Русский](RU-CSharp-Using-System-Runtime-CompilerServices) · [English](EN-CSharp-Using-System-Runtime-CompilerServices) · [Deutsch](DE-CSharp-Using-System-Runtime-CompilerServices) · [Français](FR-CSharp-Using-System-Runtime-CompilerServices) · [Italiano](IT-CSharp-Using-System-Runtime-CompilerServices) · [Español](ES-CSharp-Using-System-Runtime-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-CompilerServices) · [日本語](JA-CSharp-Using-System-Runtime-CompilerServices) · [한국어](KO-CSharp-Using-System-Runtime-CompilerServices)

# `using System.Runtime.CompilerServices;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Expose les attributs et les utilitaires utilisés par le compilateur et l’environnement d’exécution.

Type représentatif `CallerMemberNameAttribute`.

## Quand l’utiliser

Placez `[CallerMemberName]` sur un paramètre facultatif pour fournir automatiquement le nom du membre appelant à un utilitaire de journalisation.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.CompilerServices;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- L’assemblage transfère les types à une autre DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
