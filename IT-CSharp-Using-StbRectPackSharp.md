[Українська](CSharp-Using-StbRectPackSharp) · [Русский](RU-CSharp-Using-StbRectPackSharp) · [English](EN-CSharp-Using-StbRectPackSharp) · [Deutsch](DE-CSharp-Using-StbRectPackSharp) · [Français](FR-CSharp-Using-StbRectPackSharp) · [Italiano](IT-CSharp-Using-StbRectPackSharp) · [Español](ES-CSharp-Using-StbRectPackSharp) · [繁體中文](ZH-TW-CSharp-Using-StbRectPackSharp) · [日本語](JA-CSharp-Using-StbRectPackSharp) · [한국어](KO-CSharp-Using-StbRectPackSharp)

# `using StbRectPackSharp;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce componenti per disporre rettangoli negli atlanti di texture.

Tipo rappresentativo `Packer`.

## Quando usarlo

Usa `Packer` nel rendering per assegnare aree rettangolari a più sprite piccoli in un atlante condiviso.

## Disponibilità nel motore

- Direttiva esplicita `using StbRectPackSharp;`
- Client grafico, Sessione in background, Editor offline
- Assembly `ClassicUO.Utility.dll`

## Esempio breve · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
