[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce code asincrone tra produttori e consumatori con o senza limiti di capacità.

Tipo rappresentativo `Channel`.

## Quando usarlo

Usa `Channel.CreateBounded` se i produttori possono essere più rapidi dei consumatori e occorre limitare gli elementi in attesa in memoria.

## Disponibilità nel motore

- Direttiva esplicita `using System.Threading.Channels;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Threading.Channels.dll`

## Esempio breve · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## Argomenti correlati

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
