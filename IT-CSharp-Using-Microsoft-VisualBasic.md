[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Funzioni per stringhe e conversioni condivise con Visual Basic.

Tipo rappresentativo `Strings`.

## Quando usarlo

Mantieni il comportamento di una routine VB migrata che estrae gli ultimi caratteri di un identificatore.

## Disponibilità nel motore

- Direttiva esplicita `using Microsoft.VisualBasic;`
- Client grafico, Sessione in background, Editor offline
- Assembly `Microsoft.VisualBasic.Core.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## Esempio breve · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## Argomenti correlati

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
