[Українська](CSharp-Using-System-Drawing) · [Русский](RU-CSharp-Using-System-Drawing) · [English](EN-CSharp-Using-System-Drawing) · [Deutsch](DE-CSharp-Using-System-Drawing) · [Français](FR-CSharp-Using-System-Drawing) · [Italiano](IT-CSharp-Using-System-Drawing) · [Español](ES-CSharp-Using-System-Drawing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing) · [日本語](JA-CSharp-Using-System-Drawing) · [한국어](KO-CSharp-Using-System-Drawing)

# `using System.Drawing;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Geometria 2D e colore. L’esempio usa le primitive portabili.

Tipo rappresentativo `Rectangle`.

## Quando usarlo

Verifica se un punto ricade nel rettangolo dell’interfaccia prima di disegnare o instradare l’input.

## Disponibilità nel motore

- Direttiva esplicita `using System.Drawing;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

## Esempio breve · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

## Argomenti correlati

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`
