[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lit et écrit le JSON pour le code basé sur des contrats de données.

Type représentatif `DataContractJsonSerializer`.

## Quand l’utiliser

Utilisez `DataContractJsonSerializer` pour rester compatible avec un client qui dépend déjà de sa représentation JSON.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.Json;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.DataContractSerialization.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
