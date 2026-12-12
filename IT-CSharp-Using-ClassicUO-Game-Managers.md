[Українська](CSharp-Using-ClassicUO-Game-Managers) · [Русский](RU-CSharp-Using-ClassicUO-Game-Managers) · [English](EN-CSharp-Using-ClassicUO-Game-Managers) · [Deutsch](DE-CSharp-Using-ClassicUO-Game-Managers) · [Français](FR-CSharp-Using-ClassicUO-Game-Managers) · [Italiano](IT-CSharp-Using-ClassicUO-Game-Managers) · [Español](ES-CSharp-Using-ClassicUO-Game-Managers) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game-Managers) · [日本語](JA-CSharp-Using-ClassicUO-Game-Managers) · [한국어](KO-CSharp-Using-ClassicUO-Game-Managers)

# `using ClassicUO.Game.Managers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Gestori del client per la cronologia di selezione dei personaggi.

Tipo rappresentativo `LastCharacterInfo`.

## Quando usarlo

Crea una voce di prova per l’ultimo personaggio selezionato.

## Disponibilità nel motore

- Direttiva esplicita `using ClassicUO.Game.Managers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `cuo.dll`

## Esempio breve · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

## Argomenti correlati

- [UO API](IT-Runtime-API-Alphabetical-Index)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
