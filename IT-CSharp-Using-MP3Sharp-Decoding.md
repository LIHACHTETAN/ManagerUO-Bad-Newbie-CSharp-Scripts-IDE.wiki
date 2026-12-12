[Українська](CSharp-Using-MP3Sharp-Decoding) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding) · [English](EN-CSharp-Using-MP3Sharp-Decoding) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding) · [Français](FR-CSharp-Using-MP3Sharp-Decoding) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding) · [Español](ES-CSharp-Using-MP3Sharp-Decoding) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding)

# `using MP3Sharp.Decoding;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene il lettore del flusso di bit MP3, il decoder e i metadati dei frame.

Tipo rappresentativo `Decoder`.

## Quando usarlo

Prova `Decoder` con un frame MP3 noto per isolare un problema di lettura o decodifica.

## Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp.Decoding;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

## Esempio breve · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

## Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
