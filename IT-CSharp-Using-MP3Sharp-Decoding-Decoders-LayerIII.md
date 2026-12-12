[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definisce i metadati dei granuli e dei fattori di scala di MPEG Layer III.

Tipo rappresentativo `GranuleInfo`.

## Quando usarlo

Usa `GranuleInfo` per confrontare i metadati dei granuli di un frame e un canale nel debug MPEG Layer III.

## Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

## Esempio breve · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
