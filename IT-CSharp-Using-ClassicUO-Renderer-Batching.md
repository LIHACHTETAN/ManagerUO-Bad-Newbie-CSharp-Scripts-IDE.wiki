[Українська](CSharp-Using-ClassicUO-Renderer-Batching) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Batching) · [English](EN-CSharp-Using-ClassicUO-Renderer-Batching) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Batching) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Batching) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Batching) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Batching) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Batching) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Batching) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Batching)

# `using ClassicUO.Renderer.Batching;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Comandi grafici raggruppati in batch.

Tipo rappresentativo `BatchCommand`.

## Quando usarlo

Controlla la dimensione del comando durante l’analisi di un batch.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Batching;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
