[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Identifie l’API BinaryFormatter obsolète pour les travaux de migration.

Type représentatif `BinaryFormatter`.

## Quand l’utiliser

Lors d’une migration de format, repérez `BinaryFormatter` et prévoyez son remplacement par un format pris en charge à schéma explicite.

Les méthodes de sérialisation intégrées de BinaryFormatter lèvent PlatformNotSupportedException sous .NET 10.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.Formatters.Binary;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Runtime.Serialization.Formatters.dll`
- L’assemblage transfère les types à une autre DLL `System.Runtime.Serialization.Formatters.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## Rubriques associées

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
