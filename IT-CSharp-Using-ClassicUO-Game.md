[Українська](CSharp-Using-ClassicUO-Game) · [Русский](RU-CSharp-Using-ClassicUO-Game) · [English](EN-CSharp-Using-ClassicUO-Game) · [Deutsch](DE-CSharp-Using-ClassicUO-Game) · [Français](FR-CSharp-Using-ClassicUO-Game) · [Italiano](IT-CSharp-Using-ClassicUO-Game) · [Español](ES-CSharp-Using-ClassicUO-Game) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game) · [日本語](JA-CSharp-Using-ClassicUO-Game) · [한국어](KO-CSharp-Using-ClassicUO-Game)

# `using ClassicUO.Game;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Integrazione del client con il mondo di gioco e le mappe dinamiche.

Tipo rappresentativo `UltimaLive`.

## Quando usarlo

Leggi UltimaLiveActive in un rapporto sullo stato del client.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Game;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
