[Українська](CSharp-Using-System-IO-Compression) · [Русский](RU-CSharp-Using-System-IO-Compression) · [English](EN-CSharp-Using-System-IO-Compression) · [Deutsch](DE-CSharp-Using-System-IO-Compression) · [Français](FR-CSharp-Using-System-IO-Compression) · [Italiano](IT-CSharp-Using-System-IO-Compression) · [Español](ES-CSharp-Using-System-IO-Compression) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Compression) · [日本語](JA-CSharp-Using-System-IO-Compression) · [한국어](KO-CSharp-Using-System-IO-Compression)

# `using System.IO.Compression;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Comprime i flussi e crea o legge archivi ZIP.

Tipo rappresentativo `ZipArchive`.

## Quando usarlo

Per riunire più file in uno ZIP, assegna un nome a ogni voce con `ZipArchive.CreateEntry` e chiudi l’archivio con `Dispose` per completarne la scrittura.

## Disponibilità nel motore

- Direttiva esplicita `using System.IO.Compression;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

## Esempio breve · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

## Argomenti correlati

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
