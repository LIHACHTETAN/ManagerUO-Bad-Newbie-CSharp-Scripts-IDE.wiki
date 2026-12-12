[Українська](CSharp-Using-ClassicUO-Renderer) · [Русский](RU-CSharp-Using-ClassicUO-Renderer) · [English](EN-CSharp-Using-ClassicUO-Renderer) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer) · [Français](FR-CSharp-Using-ClassicUO-Renderer) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer) · [Español](ES-CSharp-Using-ClassicUO-Renderer) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer) · [日本語](JA-CSharp-Using-ClassicUO-Renderer) · [한국어](KO-CSharp-Using-ClassicUO-Renderer)

# `using ClassicUO.Renderer;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Descrittori degli sprite, atlanti delle texture e funzioni del renderer.

Tipo rappresentativo `SpriteInfo`.

## Quando usarlo

Verifica che lo sprite contenga una texture prima di disegnarlo.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
