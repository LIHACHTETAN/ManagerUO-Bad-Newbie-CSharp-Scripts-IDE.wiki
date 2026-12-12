[Українська](CSharp-Using-System-Net-ServerSentEvents) · [Русский](RU-CSharp-Using-System-Net-ServerSentEvents) · [English](EN-CSharp-Using-System-Net-ServerSentEvents) · [Deutsch](DE-CSharp-Using-System-Net-ServerSentEvents) · [Français](FR-CSharp-Using-System-Net-ServerSentEvents) · [Italiano](IT-CSharp-Using-System-Net-ServerSentEvents) · [Español](ES-CSharp-Using-System-Net-ServerSentEvents) · [繁體中文](ZH-TW-CSharp-Using-System-Net-ServerSentEvents) · [日本語](JA-CSharp-Using-System-Net-ServerSentEvents) · [한국어](KO-CSharp-Using-System-Net-ServerSentEvents)

# `using System.Net.ServerSentEvents;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Analizza e formatta flussi Server-Sent Events.

Tipo rappresentativo `SseParser`.

## Quando usarlo

Usa `SseParser` per leggere un evento completo alla volta se il server mantiene aperto un flusso `text/event-stream`.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.ServerSentEvents;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.ServerSentEvents.dll`

## Esempio breve · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
