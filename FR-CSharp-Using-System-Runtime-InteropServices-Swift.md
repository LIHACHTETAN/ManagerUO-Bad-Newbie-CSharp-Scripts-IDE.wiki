[Українська](CSharp-Using-System-Runtime-InteropServices-Swift) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Swift) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Swift) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Swift) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Swift) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Swift) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Swift) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Swift) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Swift) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Swift)

# `using System.Runtime.InteropServices.Swift;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Modélise les valeurs transmises selon la convention d’appel de Swift.

Type représentatif `SwiftError`.

## Quand l’utiliser

Utilisez `SwiftError` lorsqu’une déclaration native à la frontière de l’ABI Swift représente son paramètre d’erreur dédié.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.Swift;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
