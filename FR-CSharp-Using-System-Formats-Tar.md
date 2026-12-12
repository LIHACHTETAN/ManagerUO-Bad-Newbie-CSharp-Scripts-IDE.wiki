[Українська](CSharp-Using-System-Formats-Tar) · [Русский](RU-CSharp-Using-System-Formats-Tar) · [English](EN-CSharp-Using-System-Formats-Tar) · [Deutsch](DE-CSharp-Using-System-Formats-Tar) · [Français](FR-CSharp-Using-System-Formats-Tar) · [Italiano](IT-CSharp-Using-System-Formats-Tar) · [Español](ES-CSharp-Using-System-Formats-Tar) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Tar) · [日本語](JA-CSharp-Using-System-Formats-Tar) · [한국어](KO-CSharp-Using-System-Formats-Tar)

# `using System.Formats.Tar;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lecture et écriture des en-têtes et entrées d’archives TAR.

Type représentatif `TarWriter`.

## Quand l’utiliser

Créez une petite archive en mémoire avant d’enregistrer ou de transmettre ses octets.

## Disponibilité dans le moteur

- Directive explicite `using System.Formats.Tar;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Formats.Tar.dll`

## Exemple court · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

## Rubriques associées

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`
