[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Mappe une région en mémoire pour accéder aux données binaires par décalage.

Type représentatif `MemoryMappedFile`.

## Quand l’utiliser

Utilisez une vue mappée pour accéder plusieurs fois à des champs binaires de décalage connu, après avoir vérifié que la plage demandée tient dans la vue.

## Disponibilité dans le moteur

- Directive explicite `using System.IO.MemoryMappedFiles;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.MemoryMappedFiles.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.MemoryMappedFiles.dll`

## Exemple court · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## Rubriques associées

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
