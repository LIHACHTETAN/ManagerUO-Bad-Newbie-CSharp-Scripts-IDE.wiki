[Українська](CSharp-Using-Microsoft-Xna-Framework-Audio) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Audio) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Audio) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Audio) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Audio) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Audio)

# `using Microsoft.Xna.Framework.Audio;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Effetti sonori, audio in streaming e canali audio di FNA.

Tipo rappresentativo `AudioChannels`.

## Quando usarlo

Registra la disposizione dei canali nei metadati di una clip.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Audio;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
