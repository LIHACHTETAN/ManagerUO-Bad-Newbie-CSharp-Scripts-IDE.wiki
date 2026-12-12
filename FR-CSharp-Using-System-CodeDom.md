[Українська](CSharp-Using-System-CodeDom) · [Русский](RU-CSharp-Using-System-CodeDom) · [English](EN-CSharp-Using-System-CodeDom) · [Deutsch](DE-CSharp-Using-System-CodeDom) · [Français](FR-CSharp-Using-System-CodeDom) · [Italiano](IT-CSharp-Using-System-CodeDom) · [Español](ES-CSharp-Using-System-CodeDom) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom) · [日本語](JA-CSharp-Using-System-CodeDom) · [한국어](KO-CSharp-Using-System-CodeDom)

# `using System.CodeDom;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Types qui représentent le code source sous forme d’arbre d’objets.

Type représentatif `CodeTypeDeclaration`.

## Quand l’utiliser

Décrivez une classe et ses membres avant la génération de code dans un pipeline CodeDOM existant. Requiert System.CodeDom.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.CodeDom;`
- Assemblages `System.CodeDom.dll`
- L’assemblage transfère les types à une autre DLL `System.CodeDom.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

## Rubriques associées

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`
