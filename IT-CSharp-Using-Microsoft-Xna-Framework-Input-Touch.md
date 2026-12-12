[Українська](CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input-Touch)

# `using Microsoft.Xna.Framework.Input.Touch;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contatti tattili, gesti e funzionalità dei dispositivi touch.

Tipo rappresentativo `TouchLocationState`.

## Quando usarlo

Gestisci pressione, movimento e rilascio in un adattatore di input.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Input.Touch;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
