[Українська](CSharp-Using-System-Text-RegularExpressions) · [Русский](RU-CSharp-Using-System-Text-RegularExpressions) · [English](EN-CSharp-Using-System-Text-RegularExpressions) · [Deutsch](DE-CSharp-Using-System-Text-RegularExpressions) · [Français](FR-CSharp-Using-System-Text-RegularExpressions) · [Italiano](IT-CSharp-Using-System-Text-RegularExpressions) · [Español](ES-CSharp-Using-System-Text-RegularExpressions) · [繁體中文](ZH-TW-CSharp-Using-System-Text-RegularExpressions) · [日本語](JA-CSharp-Using-System-Text-RegularExpressions) · [한국어](KO-CSharp-Using-System-Text-RegularExpressions)

# `using System.Text.RegularExpressions;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Cerca, convalida e sostituisce testo in base a modelli.

Tipo rappresentativo `Regex`.

## Quando usarlo

Usa `Regex.Match` per estrarre una porzione di testo in un formato noto, come il numero in una riga di conteggio.

## Disponibilità nel motore

- Direttiva esplicita `using System.Text.RegularExpressions;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Text.RegularExpressions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Text.RegularExpressions.dll`

## Esempio breve · .cs

```csharp
using System.Text.RegularExpressions;

System.Console.WriteLine(typeof(Regex).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Text.RegularExpressions;
using System;

var match = Regex.Match("ore: 42", @"\d+");
Console.WriteLine(match.Value);
```

## Argomenti correlati

- [Microsoft Learn · System.Text.RegularExpressions](https://learn.microsoft.com/dotnet/api/system.text.regularexpressions?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
