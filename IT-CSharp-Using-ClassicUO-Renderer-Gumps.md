[Українська](CSharp-Using-ClassicUO-Renderer-Gumps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Gumps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Gumps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Gumps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Gumps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Gumps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Gumps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Gumps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Gumps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Gumps)

# `using ClassicUO.Renderer.Gumps;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Texture e sprite delle finestre gump del client.

Tipo rappresentativo `Gump`.

## Quando usarlo

Leggi la larghezza dello sprite nell’atlante inizializzato per disporre un pannello.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Renderer.Gumps;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Renderer.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
