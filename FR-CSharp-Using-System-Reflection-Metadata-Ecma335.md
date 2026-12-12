[Українська](CSharp-Using-System-Reflection-Metadata-Ecma335) · [Русский](RU-CSharp-Using-System-Reflection-Metadata-Ecma335) · [English](EN-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Français](FR-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Español](ES-CSharp-Using-System-Reflection-Metadata-Ecma335) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata-Ecma335) · [日本語](JA-CSharp-Using-System-Reflection-Metadata-Ecma335) · [한국어](KO-CSharp-Using-System-Reflection-Metadata-Ecma335)

# `using System.Reflection.Metadata.Ecma335;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Construit ou décode des tables et des jetons de métadonnées conformes à ECMA-335.

Type représentatif `MetadataBuilder`.

## Quand l’utiliser

Utilisez `MetadataBuilder.GetOrAddString` pour obtenir un handle de chaîne à placer dans une ligne de métadonnées .NET.

## Disponibilité dans le moteur

- Directive explicite `using System.Reflection.Metadata.Ecma335;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Reflection.Metadata.dll`

## Exemple court · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

## Rubriques associées

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
