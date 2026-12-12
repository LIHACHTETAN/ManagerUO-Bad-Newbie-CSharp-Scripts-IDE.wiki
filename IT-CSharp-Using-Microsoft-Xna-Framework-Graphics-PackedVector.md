[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector)

# `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresentazioni compatte di componenti di vertici e pixel.

Tipo rappresentativo `HalfVector2`.

## Quando usarlo

Memorizza due valori a precisione dimezzata in una risorsa e recuperali durante la verifica.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
