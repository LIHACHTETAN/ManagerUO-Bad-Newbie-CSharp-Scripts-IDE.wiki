[Українська](CSharp-Using-System-CodeDom-Compiler) · [Русский](RU-CSharp-Using-System-CodeDom-Compiler) · [English](EN-CSharp-Using-System-CodeDom-Compiler) · [Deutsch](DE-CSharp-Using-System-CodeDom-Compiler) · [Français](FR-CSharp-Using-System-CodeDom-Compiler) · [Italiano](IT-CSharp-Using-System-CodeDom-Compiler) · [Español](ES-CSharp-Using-System-CodeDom-Compiler) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom-Compiler) · [日本語](JA-CSharp-Using-System-CodeDom-Compiler) · [한국어](KO-CSharp-Using-System-CodeDom-Compiler)

# `using System.CodeDom.Compiler;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Métadonnées et outils pour générateurs de code source. GeneratedCodeAttribute appartient à la bibliothèque d’exécution.

Type représentatif `GeneratedCodeAttribute`.

## Quand l’utiliser

Annotez les déclarations générées avec le nom et la version de l’outil.

## Disponibilité dans le moteur

- Directive explicite `using System.CodeDom.Compiler;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

## Rubriques associées

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`
