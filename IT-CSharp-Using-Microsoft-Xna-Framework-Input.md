[Українська](CSharp-Using-Microsoft-Xna-Framework-Input) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input)

# `using Microsoft.Xna.Framework.Input;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tastiera, controller, mouse e relativi stati.

Tipo rappresentativo `Keys`.

## Quando usarlo

Rappresenta un tasto rapido nel modello delle associazioni prima di leggere l’hardware.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Input;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
