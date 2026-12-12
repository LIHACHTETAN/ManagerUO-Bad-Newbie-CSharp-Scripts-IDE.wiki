[Українська](CSharp-Using-ClassicUO-Assets) · [Русский](RU-CSharp-Using-ClassicUO-Assets) · [English](EN-CSharp-Using-ClassicUO-Assets) · [Deutsch](DE-CSharp-Using-ClassicUO-Assets) · [Français](FR-CSharp-Using-ClassicUO-Assets) · [Italiano](IT-CSharp-Using-ClassicUO-Assets) · [Español](ES-CSharp-Using-ClassicUO-Assets) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Assets) · [日本語](JA-CSharp-Using-ClassicUO-Assets) · [한국어](KO-CSharp-Using-ClassicUO-Assets)

# `using ClassicUO.Assets;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Caricatori di grafica, animazioni, mappe, tavolozze e tessere.

Tipo rappresentativo `TileFlag`.

## Quando usarlo

Esamina le proprietà di una tessera con TileFlag in uno strumento per le risorse.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Assets;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Assets.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
