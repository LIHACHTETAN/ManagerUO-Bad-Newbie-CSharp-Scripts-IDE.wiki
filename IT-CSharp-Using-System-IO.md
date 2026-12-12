[Українська](CSharp-Using-System-IO) · [Русский](RU-CSharp-Using-System-IO) · [English](EN-CSharp-Using-System-IO) · [Deutsch](DE-CSharp-Using-System-IO) · [Français](FR-CSharp-Using-System-IO) · [Italiano](IT-CSharp-Using-System-IO) · [Español](ES-CSharp-Using-System-IO) · [繁體中文](ZH-TW-CSharp-Using-System-IO) · [日本語](JA-CSharp-Using-System-IO) · [한국어](KO-CSharp-Using-System-IO)

# `using System.IO;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Legge e scrive dati nei flussi e nei file e gestisce le directory.

Tipo rappresentativo `MemoryStream`.

## Quando usarlo

Usa `MemoryStream` per verificare la lettura e la scrittura di byte tramite la stessa interfaccia `Stream` usata per i file in produzione.

## Disponibilità nel motore

- Direttiva esplicita `using System.IO;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.FileSystem.AccessControl.dll`, `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.IO.Packaging.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.IO;

System.Console.WriteLine(typeof(MemoryStream).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO;
using System;

using var stream = new MemoryStream();
stream.WriteByte(65);
stream.Position = 0;
Console.WriteLine(stream.ReadByte());
```

## Argomenti correlati

- [Microsoft Learn · System.IO](https://learn.microsoft.com/dotnet/api/system.io?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
