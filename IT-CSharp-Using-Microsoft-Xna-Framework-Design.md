[Українська](CSharp-Using-Microsoft-Xna-Framework-Design) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Design) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Design) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Design) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Design) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Design) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Design) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Design) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Design) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Design)

# `using Microsoft.Xna.Framework.Design;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Convertitori di tipi matematici FNA e valori di progettazione.

Tipo rappresentativo `Vector2Converter`.

## Quando usarlo

Leggi o converti un vettore in una griglia di proprietà che supporta TypeConverter.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Design;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
