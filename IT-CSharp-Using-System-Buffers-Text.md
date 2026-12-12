[Українська](CSharp-Using-System-Buffers-Text) · [Русский](RU-CSharp-Using-System-Buffers-Text) · [English](EN-CSharp-Using-System-Buffers-Text) · [Deutsch](DE-CSharp-Using-System-Buffers-Text) · [Français](FR-CSharp-Using-System-Buffers-Text) · [Italiano](IT-CSharp-Using-System-Buffers-Text) · [Español](ES-CSharp-Using-System-Buffers-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Text) · [日本語](JA-CSharp-Using-System-Buffers-Text) · [한국어](KO-CSharp-Using-System-Buffers-Text)

# `using System.Buffers.Text;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Analisi e formattazione in buffer UTF-8.

Tipo rappresentativo `Utf8Parser`.

## Quando usarlo

Estrai il numero iniziale e riprendi dal conteggio di byte consumati.

## Disponibilità nel motore

- Direttiva esplicita `using System.Buffers.Text;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

## Argomenti correlati

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`
