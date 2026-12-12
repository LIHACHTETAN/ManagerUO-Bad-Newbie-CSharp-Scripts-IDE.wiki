[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders)

# `using MP3Sharp.Decoding.Decoders;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definisce l’interfaccia del decoder e le implementazioni per i singoli layer MPEG.

Tipo rappresentativo `IFrameDecoder`.

## Quando usarlo

Controlla l’implementazione di `IFrameDecoder` per identificare il decoder di un determinato livello MPEG.

## Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding.Decoders;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

## Esempio breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

## Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
