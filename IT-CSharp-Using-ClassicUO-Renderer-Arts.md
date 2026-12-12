[Українська](CSharp-Using-ClassicUO-Renderer-Arts) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Arts) · [English](EN-CSharp-Using-ClassicUO-Renderer-Arts) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Arts) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Arts) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Arts) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Arts) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Arts) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Arts) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Arts)

# `using ClassicUO.Renderer.Arts;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Grafica per oggetti e terreno nel renderer.

Tipo rappresentativo `Art`.

## Quando usarlo

Cerca uno sprite in un atlante inizializzato. Il test offline passa null.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Arts;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
