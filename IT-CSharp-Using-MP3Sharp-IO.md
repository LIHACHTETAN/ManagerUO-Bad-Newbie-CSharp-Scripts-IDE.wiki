[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce funzioni di supporto per dati RIFF/WAV e per l’uscita audio con buffer.

Tipo rappresentativo `WaveFile`.

## Quando usarlo

Usa `WaveFile` per salvare l’output PCM di un test del decoder come RIFF/WAV e ascoltarlo o confrontarlo.

## Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.IO;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

## Esempio breve · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
