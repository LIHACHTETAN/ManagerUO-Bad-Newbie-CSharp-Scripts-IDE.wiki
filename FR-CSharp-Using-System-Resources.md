[Українська](CSharp-Using-System-Resources) · [Русский](RU-CSharp-Using-System-Resources) · [English](EN-CSharp-Using-System-Resources) · [Deutsch](DE-CSharp-Using-System-Resources) · [Français](FR-CSharp-Using-System-Resources) · [Italiano](IT-CSharp-Using-System-Resources) · [Español](ES-CSharp-Using-System-Resources) · [繁體中文](ZH-TW-CSharp-Using-System-Resources) · [日本語](JA-CSharp-Using-System-Resources) · [한국어](KO-CSharp-Using-System-Resources)

# `using System.Resources;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lit, écrit et sélectionne les ressources compilées localisées.

Type représentatif `ResourceWriter`.

## Quand l’utiliser

Utilisez `ResourceWriter` pour transformer des paires clé-valeur, comme les libellés d’interface, en données binaires `.resources`.

## Disponibilité dans le moteur

- Directive explicite `using System.Resources;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

## Rubriques associées

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
