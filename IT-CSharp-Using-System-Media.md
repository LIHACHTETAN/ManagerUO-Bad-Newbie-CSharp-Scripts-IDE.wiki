[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Riproduce suoni WAV e segnali acustici di sistema di Windows.

Tipo rappresentativo `SoundPlayer`.

## Quando usarlo

Imposta `SoundPlayer.SoundLocation` per una breve notifica WAV di Windows che l’applicazione riprodurrà separatamente.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Media;`
- Assembly `System.Windows.Extensions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Windows.Extensions.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## Argomenti correlati

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
