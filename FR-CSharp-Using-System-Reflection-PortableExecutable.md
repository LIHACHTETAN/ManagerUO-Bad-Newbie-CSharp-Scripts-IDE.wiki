[Українська](CSharp-Using-System-Reflection-PortableExecutable) · [Русский](RU-CSharp-Using-System-Reflection-PortableExecutable) · [English](EN-CSharp-Using-System-Reflection-PortableExecutable) · [Deutsch](DE-CSharp-Using-System-Reflection-PortableExecutable) · [Français](FR-CSharp-Using-System-Reflection-PortableExecutable) · [Italiano](IT-CSharp-Using-System-Reflection-PortableExecutable) · [Español](ES-CSharp-Using-System-Reflection-PortableExecutable) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-PortableExecutable) · [日本語](JA-CSharp-Using-System-Reflection-PortableExecutable) · [한국어](KO-CSharp-Using-System-Reflection-PortableExecutable)

# `using System.Reflection.PortableExecutable;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Inspecte les en-têtes PE et CLR dans les exécutables et les DLL.

Type représentatif `PEReader`.

## Quand l’utiliser

Vérifiez avec `PEReader.HasMetadata` si une DLL sur disque contient des métadonnées .NET avant d’inspecter les tables.

## Disponibilité dans le moteur

- Directive explicite `using System.Reflection.PortableExecutable;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Reflection.Metadata.dll`

## Exemple court · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

## Rubriques associées

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
