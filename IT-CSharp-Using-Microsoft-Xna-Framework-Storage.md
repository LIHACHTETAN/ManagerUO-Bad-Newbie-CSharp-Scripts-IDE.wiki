[Українська](CSharp-Using-Microsoft-Xna-Framework-Storage) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Storage) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Storage) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Storage) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Storage) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Storage)

# `using Microsoft.Xna.Framework.Storage;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Dispositivi di archiviazione e contenitori di salvataggio compatibili con XNA.

Tipo rappresentativo `StorageContainer`.

## Quando usarlo

Individua l’API di salvataggio di un’applicazione migrata. L’accesso ai dati richiede un contenitore inizializzato.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Storage;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
