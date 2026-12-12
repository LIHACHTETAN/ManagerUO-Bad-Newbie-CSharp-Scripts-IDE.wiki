[Українська](CSharp-Using-Microsoft-Xna-Framework) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework) · [English](EN-CSharp-Using-Microsoft-Xna-Framework) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework)

# `using Microsoft.Xna.Framework;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Geometria, colori e tipi matematici compatibili con XNA in FNA.

Tipo rappresentativo `Vector2`.

## Quando usarlo

Calcola una distanza bidimensionale con Vector2 in una mappa o in un layout.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
