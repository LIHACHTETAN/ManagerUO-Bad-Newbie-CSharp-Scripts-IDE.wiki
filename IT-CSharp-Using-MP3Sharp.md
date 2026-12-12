[Українська](CSharp-Using-MP3Sharp) · [Русский](RU-CSharp-Using-MP3Sharp) · [English](EN-CSharp-Using-MP3Sharp) · [Deutsch](DE-CSharp-Using-MP3Sharp) · [Français](FR-CSharp-Using-MP3Sharp) · [Italiano](IT-CSharp-Using-MP3Sharp) · [Español](ES-CSharp-Using-MP3Sharp) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp) · [日本語](JA-CSharp-Using-MP3Sharp) · [한국어](KO-CSharp-Using-MP3Sharp)

# `using MP3Sharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce un flusso che decodifica i frame MP3 in dati PCM.

Tipo rappresentativo `MP3Stream`.

## Quando usarlo

Usa `MP3Stream` se un componente audio deve leggere PCM tramite `Stream` da una sorgente di frame MP3 compressi.

## Disponibilità nel motore

- Direttiva esplicita `using MP3Sharp;`
- Client grafico, Sessione in background, Editor offline
- Assembly `MP3Sharp.dll`

## Esempio breve · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

## Argomenti correlati

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
