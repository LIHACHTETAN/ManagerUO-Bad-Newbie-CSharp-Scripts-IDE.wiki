[Українська](CSharp-Using-System-Diagnostics-SymbolStore) · [Русский](RU-CSharp-Using-System-Diagnostics-SymbolStore) · [English](EN-CSharp-Using-System-Diagnostics-SymbolStore) · [Deutsch](DE-CSharp-Using-System-Diagnostics-SymbolStore) · [Français](FR-CSharp-Using-System-Diagnostics-SymbolStore) · [Italiano](IT-CSharp-Using-System-Diagnostics-SymbolStore) · [Español](ES-CSharp-Using-System-Diagnostics-SymbolStore) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-SymbolStore) · [日本語](JA-CSharp-Using-System-Diagnostics-SymbolStore) · [한국어](KO-CSharp-Using-System-Diagnostics-SymbolStore)

# `using System.Diagnostics.SymbolStore;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contrats et types de jetons pour les magasins de symboles de débogage.

Type représentatif `SymbolToken`.

## Quand l’utiliser

Transmettez ou examinez un jeton de symbole dans un ancien outil de traitement des symboles.

## Disponibilité dans le moteur

- Directive explicite `using System.Diagnostics.SymbolStore;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Diagnostics.StackTrace.dll`, `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Diagnostics.SymbolStore;

System.Console.WriteLine(typeof(SymbolToken).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Diagnostics.SymbolStore;

var token = new SymbolToken(0x06000001);
Console.WriteLine($"0x{token.GetToken():X8}");
```

## Rubriques associées

- [Microsoft Learn · System.Diagnostics.SymbolStore](https://learn.microsoft.com/dotnet/api/system.diagnostics.symbolstore?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.symbolstore?view=net-10.0`
