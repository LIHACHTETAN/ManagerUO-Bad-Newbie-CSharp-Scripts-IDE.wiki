[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les énumérations de compatibilité des anciennes API de mise en forme.

Type représentatif `TypeFilterLevel`.

## Quand l’utiliser

Lors d’une migration de données anciennes, interprétez `TypeFilterLevel` comme un paramètre de l’ancien formateur.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Serialization.Formatters;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Runtime.Serialization.Formatters.dll`
- L’assemblage transfère les types à une autre DLL `System.Runtime.Serialization.Formatters.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
