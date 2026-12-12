[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI)

# `using MP3Sharp.Decoding.Decoders.LayerI;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene l’implementazione della decodifica delle sottobande MPEG Layer I.

Tipo rappresentativo `SubbandLayer1`.

## Quando usarlo

Esamina `SubbandLayer1` con un campione MPEG Layer I quando il difetto riguarda le sottobande.

## Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding.Decoders.LayerI;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

## Esempio breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

## Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
