[Українська](CSharp-Using-StbTextEditSharp) · [Русский](RU-CSharp-Using-StbTextEditSharp) · [English](EN-CSharp-Using-StbTextEditSharp) · [Deutsch](DE-CSharp-Using-StbTextEditSharp) · [Français](FR-CSharp-Using-StbTextEditSharp) · [Italiano](IT-CSharp-Using-StbTextEditSharp) · [Español](ES-CSharp-Using-StbTextEditSharp) · [繁體中文](ZH-TW-CSharp-Using-StbTextEditSharp) · [日本語](JA-CSharp-Using-StbTextEditSharp) · [한국어](KO-CSharp-Using-StbTextEditSharp)

# `using StbTextEditSharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce componenti per lo stato di modifica, il cursore, la selezione e l’annullamento nei controlli di testo.

Tipo rappresentativo `TextEdit`.

## Quando usarlo

Usa `TextEdit` in un campo personalizzato per gestire il cursore, la selezione e l’annullamento separatamente dal rendering.

## Disponibilità nel motore

- Direttiva esplicita `using StbTextEditSharp;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

## Esempio breve · .cs

```csharp
using StbTextEditSharp;

System.Console.WriteLine(typeof(TextEdit).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using StbTextEditSharp;
using System;

Console.WriteLine(typeof(TextEdit).Assembly.GetName().Name);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
