[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Pianifica eventi singoli o ricorrenti alla scadenza dell’intervallo di un timer.

Tipo rappresentativo `Timer`.

## Quando usarlo

Imposta `AutoReset = false` in `System.Timers.Timer` per una singola chiamata diagnostica dopo un intervallo.

## Disponibilità nel motore

- Direttiva esplicita `using System.Timers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.TypeConverter.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.TypeConverter.dll`

## Esempio breve · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## Argomenti correlati

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
