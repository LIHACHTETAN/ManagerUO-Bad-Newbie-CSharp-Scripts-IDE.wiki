[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Mappa una regione in memoria per accedere ai dati binari tramite offset.

Tipo rappresentativo `MemoryMappedFile`.

## Quando usarlo

Usa una vista mappata per accedere ripetutamente a campi binari a offset noti, verificando che l’intervallo richiesto rientri nella vista.

## Disponibilità nel motore

- Direttiva esplicita `using System.IO.MemoryMappedFiles;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.MemoryMappedFiles.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.MemoryMappedFiles.dll`

## Esempio breve · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## Argomenti correlati

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
