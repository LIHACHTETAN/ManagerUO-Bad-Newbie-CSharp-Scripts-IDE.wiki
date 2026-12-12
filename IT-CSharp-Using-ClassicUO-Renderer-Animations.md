[Українська](CSharp-Using-ClassicUO-Renderer-Animations) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Animations) · [English](EN-CSharp-Using-ClassicUO-Renderer-Animations) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Animations) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Animations) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Animations) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Animations) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Animations) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Animations) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Animations)

# `using ClassicUO.Renderer.Animations;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Dati di direzione e fotogrammi delle animazioni del gioco.

Tipo rappresentativo `AnimationDirection`.

## Quando usarlo

Controlla il numero di fotogrammi di una direzione nella diagnostica del renderer.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Animations;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
