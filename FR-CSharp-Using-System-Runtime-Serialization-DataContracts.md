[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient l’infrastructure des métadonnées de contrats de données.

Type représentatif `DataContract`.

## Quand l’utiliser

Examinez `DataContract` pour diagnostiquer le sérialiseur ou la compatibilité des assemblys avec la représentation de son contrat.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.DataContracts;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.DataContractSerialization.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.DataContractSerialization.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
