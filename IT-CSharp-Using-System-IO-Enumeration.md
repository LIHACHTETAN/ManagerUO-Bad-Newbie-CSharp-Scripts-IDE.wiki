[Українська](CSharp-Using-System-IO-Enumeration) · [Русский](RU-CSharp-Using-System-IO-Enumeration) · [English](EN-CSharp-Using-System-IO-Enumeration) · [Deutsch](DE-CSharp-Using-System-IO-Enumeration) · [Français](FR-CSharp-Using-System-IO-Enumeration) · [Italiano](IT-CSharp-Using-System-IO-Enumeration) · [Español](ES-CSharp-Using-System-IO-Enumeration) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Enumeration) · [日本語](JA-CSharp-Using-System-IO-Enumeration) · [한국어](KO-CSharp-Using-System-IO-Enumeration)

# `using System.IO.Enumeration;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Verifica i nomi dei file rispetto a modelli e supporta l’enumerazione personalizzata delle directory.

Tipo rappresentativo `FileSystemName`.

## Quando usarlo

Durante la scansione di una directory, usa `FileSystemName.MatchesSimpleExpression` per selezionare i nomi `.csx` e imposta la distinzione tra maiuscole e minuscole secondo le regole del progetto.

## Disponibilità nel motore

- Direttiva esplicita `using System.IO.Enumeration;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

## Argomenti correlati

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
