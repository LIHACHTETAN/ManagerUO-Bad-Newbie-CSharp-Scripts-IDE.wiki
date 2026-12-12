[Українська](CSharp-Using-System-IO-Compression) · [Русский](RU-CSharp-Using-System-IO-Compression) · [English](EN-CSharp-Using-System-IO-Compression) · [Deutsch](DE-CSharp-Using-System-IO-Compression) · [Français](FR-CSharp-Using-System-IO-Compression) · [Italiano](IT-CSharp-Using-System-IO-Compression) · [Español](ES-CSharp-Using-System-IO-Compression) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Compression) · [日本語](JA-CSharp-Using-System-IO-Compression) · [한국어](KO-CSharp-Using-System-IO-Compression)

# `using System.IO.Compression;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Compresse des flux et crée ou lit des archives ZIP.

Type représentatif `ZipArchive`.

## Quand l’utiliser

Pour réunir plusieurs fichiers dans un ZIP, nommez chaque entrée avec `ZipArchive.CreateEntry`, puis libérez l’archive pour finaliser son écriture.

## Disponibilité dans le moteur

- Directive explicite `using System.IO.Compression;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

## Exemple court · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

## Rubriques associées

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
